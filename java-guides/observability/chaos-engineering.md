# Chaos Engineering

## What It Does

Deliberately injects failures into production systems to uncover hidden weaknesses before they cause outages. Teams run controlled experiments that expose system behavior under failure conditions.

## Why It Matters

You can't know how a system fails until it fails. Hidden dependencies, single points of failure, and incorrect assumptions hide in every large distributed system until traffic spike, network partition, or hardware failure exposes them.

```
Traditional: Wait for failure → Diagnose → Fix → More failures hidden
Chaos:       Deliberately fail → Find weakness → Fix → System gets stronger
```

## Chaos Engineering Principles

### 1. Define Steady State

```java
@Data
public class SteadyStateHypothesis {
    private String name;
    private String metricQuery;        // PromQL query
    private double tolerance;          // Allowed deviation
    private Duration duration;         // How long to observe

    // Example: "Order API responds < 500ms for 99% of requests over 5 minutes"
}
```

### 2. Form Hypothesis

Before injecting failure, state what you expect to happen:

```
Hypothesis: "If the order-service pod dies, order success rate stays > 99% for 2 minutes
            because Kubernetes will restart it and the load balancer will route around it."

Reality:    (run experiment)
```

### 3. Inject Realistic Failures

```java
@Service
public class ChaosExecutor {
    private final KubernetesClient kubernetes;

    // Pod failure injection
    public void killPod(String namespace, String podName) {
        kubernetes.pods().inNamespace(namespace).withName(podName).delete();
    }

    // Network仿真
    public void injectNetworkLatency(String targetPod, Duration delay) {
        // Use iptables to add delay
        String cmd = String.format(
            "tc qdisc add dev eth0 root netem delay %dms", delay.toMillis());
        executeInPod(targetPod, cmd);
    }

    // CPU/Network stress
    public void stressComponent(String podName, LoadType type) {
        String image = type == LoadType.CPU
            ? "busybox stress -c 4"
            : "busybox stress -i 4";
        executeInPod(podName, image);
    }

    private void executeInPod(String pod, String command) {
        kubernetes.pods().inNamespace("default")
            .withName(pod)
            .exec("sh", "-c", command);
    }
}
```

## Netflix Chaos Toolkit Implementation

### Experiment Definition

```yaml
# chaos-experiments/order-service-failure.json
{
  "title": "Kill single order-service pod",
  "description": "Verify system survives pod death",
  "controlled": true,
  "method": [
    {
      "type": "action",
      "name": "terminate_pod",
      "provider": {
        "type": "python",
        "module": "chaosk8s.pod",
        "arguments": {
          "label_selector": "app=order-service",
          "namespace": "production",
          "mode": "one"
        }
      }
    }
  ],
  "steady-state-hypothesis": {
    "title": "Order success rate",
    "probes": [
      {
        "type": "probe",
        "name": "order-success-rate",
        "tolerance": 0.99,
        "provider": {
          "type": "python",
          "module": "httpprobe",
          "arguments": {
            "url": "http://order-service/health",
            "expected": 200
          }
        }
      }
    ]
  },
  "rollbacks": ["auto"],
  "active": true
}
```

### Running Experiments Programmatically

```java
@Service
public class ChaosExperimentRunner {
    private final RestTemplate chaosApi;

    public ChaosExperimentResult run(ChaosExperiment experiment) {
        String runId = UUID.randomUUID().toString();
        log.info("Starting chaos experiment: {} [run={}]", experiment.getTitle(), runId);

        SteadyStateHypothesis baseline = measureBaseline(experiment.getSteadyState());
        injectFailure(experiment);
        SteadyStateHypothesis actual = measureActual(experiment.getSteadyState());
        rollback(experiment);

        return new ChaosExperimentResult(runId, experiment, baseline, actual);
    }

    private SteadyStateHypothesis measureBaseline(SteadyStateHypothesis hypothesis) {
        // Measure steady state BEFORE experiment
        return hypothesis;
    }

    private SteadyStateHypothesis measureActual(SteadyStateHypothesis hypothesis) {
        // Measure during/after experiment
        return hypothesis;
    }
}
```

## Kubernetes Chaos with Litmus

### ChaosEngine CRD

```yaml
# chaosengine.yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: order-service-chaos
spec:
  appinfo:
    appns: production
    applabel: "app=order-service"
  engineState: active
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            - name: CHAOS_INTERVAL
              value: "10"
            - name: FORCE
              value: "false"
```

### Litmus Experiment Execution

```java
@Service
public class LitmusChaosExecutor {
    private final KubernetesClient kubernetes;
    private final String litmusNamespace = "litmus";

    public void runPodDeleteExperiment(String appNamespace, String appLabel) {
        ChaosEngine engine = new ChaosEngineBuilder()
            .withMetadata("order-service-chaos")
            .withSpec(engineSpec(appNamespace, appLabel))
            .build();

        kubernetes.customResourceDefinitions()
            .inNamespace(litmusNamespace)
            .create(engine);

        // Poll for result
        waitForCompletion(engine);
    }

    private ChaosEngineSpec engineSpec(String ns, String label) {
        return new ChaosEngineBuilder()
            .withAppinfo(ns, label)
            .withEngineState("active")
            .withExperiments(List.of("pod-delete"))
            .build();
    }
}
```

## Common Chaos Experiments

### Container Failure

| Experiment | Expected Behavior | Failure = |
|------------|-------------------|----------|
| Kill pod | LB routes away, K8s reschedules | Requests fail |
| OOM kill | Pod restarts, same behavior as kill | None |
| CPU throttle | Latency increases but succeeds | Failed requests spike |
| Memory leak | Pod eventually OOMKilled | Unavailability |

### Network Failure

| Experiment | Expected Behavior | Failure = |
|------------|-------------------|----------|
| DNS failure | Service unreachable | Connection errors |
| Packet loss | Timeouts, retries succeed | Latency spike |
| Latency injection | Increases response time | Within timeout = OK |
| Partition | Split-brain risk | Data inconsistency |

### Dependency Failure

| Experiment | Expected Behavior | Failure = |
|------------|-------------------|----------|
| Database unavailable | Service degrades gracefully | 500 errors |
| Redis unavailable | Cached data lost, DB fallback | Latency spike |
| Downstream API down | Circuit breaker opens | Fail fast |

## Spring Boot Chaos Integration

```java
@SpringBootApplication
public class ChaosEnabledApplication {
    @Bean
    public Aspect chaosAspect(ChaosEngine chaosEngine) {
        return new ChaosAspect(chaosEngine);
    }
}

@Aspect
@Component
public class ChaosAspect {
    private final ChaosEngine chaosEngine;
    private final AtomicBoolean active = new AtomicBoolean(false);

    @Around("@annotation(ChaosExperiment)")
    public Object interceptChaos(ProceedingJoinPoint joinPoint) throws Throwable {
        if (!active.get()) {
            return joinPoint.proceed();
        }

        String experimentName = getExperimentName(joinPoint);
        ChaosContext context = ChaosContext.builder()
            .experiment(experimentName)
            .timestamp(Instant.now())
            .build();

        try {
            chaosEngine.recordInvocation(context);
            return joinPoint.proceed();
        } catch (Exception e) {
            chaosEngine.recordFailure(context, e);
            throw e;
        }
    }
}
```

## Observability Integration

### Key Metrics to Collect

```java
@Configuration
public class ChaosMetrics {
    @Bean
    public MeterRegistry chaosMeterRegistry(MeterRegistry registry) {
        return Metrics.builder()
            .registrar(registry)
            .tag("service", "chaos")
            .build();
    }
}

@Component
public class ChaosMetricsCollector {
    private final MeterRegistry registry;

    public void recordExperimentRun(ChaosExperimentResult result) {
        registry.counter("chaos.experiment.run",
            "experiment", result.getExperiment().getName(),
            "status", result.isPassed() ? "pass" : "fail"
        ).increment();

        if (!result.isPassed()) {
            registry.counter("chaos.experiment.hidden_failure",
                "experiment", result.getExperiment().getName()
            ).increment();
        }
    }
}
```

## Safety and Rollback

### Experiment Controls

```java
@Configuration
public class ChaosSafetyConfig {
    @Bean
    public ExperimentGuard experimentGuard() {
        return new ExperimentGuard.Builder()
            .maxConcurrentExperiments(1)           // No overlapping chaos
            .requireMaintenanceWindow(true)         // Only during maintenance
            .maxBlastRadius(0.01)                   // Max 1% of system
            .automaticRollback(true)                // Auto rollback on violation
            .build();
    }
}

public class ExperimentGuard {
    public void validateRun(ChaosExperiment experiment) {
        validateMaintenanceWindow();
        validateBlastRadius(experiment);
        validateNoOtherRunning(experiment);
    }

    private void validateBlastRadius(ChaosExperiment experiment) {
        double blastRadius = experiment.getBlastRadius();
        if (blastRadius > maxBlastRadius) {
            throw new ChaosSafetyException(
                "Experiment blast radius %f exceeds max %f".formatted(
                    blastRadius, maxBlastRadius));
        }
    }
}
```

## Key Insight

> **Chaos engineering is not about breaking things — it's about finding what needs fixing before it breaks on its own.** Start with low-risk experiments, measure baseline vs experimental state, and gradually increase blast radius as you build confidence.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Chaos in production without consent | Business impact, angry customers | Run in staging first, get explicit approval |
| No steady state defined | Can't measure impact | Define metrics before experiment |
| No rollback plan | Chaos runs amok | Auto-rollback, kill switches |
| Too many simultaneous experiments | Can't isolate cause | Limit concurrent experiments |
| Only testing trivial things | Finding "safe" bugs | Progressively test harder scenarios |
