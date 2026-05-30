# Alert Fatigue

## What It Does

Strategies for reducing alert noise while maintaining system safety. Alert fatigue occurs when operators receive too many non-actionable alerts, causing them to miss critical issues or ignore the alerting system entirely.

## Why It Matters

Alert fatigue is dangerous:

```mermaid
flowchart TB
    subgraph Problem["X Alert Fatigue"]
        A1["100 alerts/day"]
        A2["On-call burns out"]
        A3["Ignores 10% of alerts"]
        A4["Critical alert buried"]
        A5["Sev1 ignored<br/>Customer data lost"]
        A1 --> A2 --> A3 --> A4 --> A5
    end

    subgraph Solution["Check Right Balance"]
        F["Too few alerts = miss problems"]
        T["Too many alerts = ignore all"]
        R["Actionable alerts only"]
    end

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Alerting Hierarchy

```mermaid
flowchart TB
    subgraph Hierarchy["Alert Severity Hierarchy"]
        P1["PagerDuty SEV1<br/>Wake up at 3am<br/>Complete service down<br/>Data corruption<br/>Security breach"]

        P2["Slack SEV2<br/>Within hours<br/>Partial degradation<br/>Elevated error rates<br/>Performance degradation"]

        P3["Dashboard SEV3/4<br/>View when convenient<br/>Anomaly detection<br/>Capacity warnings"]
    end

    P1 --> P2 --> P3

    style P1 fill:#ffcdd2
    style P2 fill:#ffe0b2
    style P3 fill:#c8e6c9
```

## Actionable Alert Design

```java
// Non-actionable alert (bad)
alert: HighMemoryUsage
expr: jvm_memory_used_bytes > 10000000000
for: 0m  // Triggers immediately
annotations:
  summary: "High memory usage"

Problem: This fires constantly, doesn't say what to do

// Actionable alert (good)
alert: OrderServiceMemoryPressure
expr: |
  (
    jvm_memory_used_bytes{purpose="order-service"} /
    jvm_memory_max_bytes{purpose="order-service"}
  ) > 0.9
for: 5m
labels:
  severity: warning
  service: order-service
  team: order-platform
annotations:
  summary: "Order service at 90%+ memory, will OOM within minutes"
  description: |
    Order service memory pressure is {{ $value | printf "%.2f" }}%
    and has been above 90% for 5 minutes.
    
    Likely cause: Memory leak or traffic spike.
    
    ACTION: Check jvm_memory allocation, consider restart if no max memory set.
    Related: Check if new deployment caused memory regression.
  runbook: "https://runbooks.example.com/order-service-memory"
```

## SLO-Based Alerting

```java
@Service
public class SloAlertEngine {
    private final ErrorBudgetRepository budgetRepository;

    @Scheduled(fixedRate = 60000)
    public void checkSloAlerts() {
        List<SloStatus> slos = sloService.getActiveSlos();

        for (SloStatus slo : slos) {
            double budgetRemaining = slo.getErrorBudgetRemainingPercent();

            if (budgetRemaining <= 0) {
                alertService.sendP1("SLO BREACHED: " + slo.getName());
            } else if (budgetRemaining < 0.25) {
                alertService.sendP2("SLO CRITICAL: " + slo.getName() +
                    " has only " + (budgetRemaining * 100) + "% error budget left");
            } else if (budgetRemaining < 0.5) {
                alertService.sendWarning("SLO WARNING: " + slo.getName() +
                    " has " + (budgetRemaining * 100) + "% error budget remaining");
            }
        }
    }
}
```

## Alert Routing

```java
@Service
public class AlertRoutingService {
    private final Map<String, Team> teamByAlert;

    public void routeAlert(Alert alert) {
        Team team = teamByAlert.get(alert.getTargetService());
        if (team == null) {
            team = getDefaultOnCall();
        }

        if (alert.isP1()) {
            pagerDutyService.trigger(team.getPdEscalationPolicy(), alert);
            slackService.notify(team.getSlackChannel(), alert);
        } else if (alert.isP2()) {
            slackService.notify(team.getSlackChannel(), alert);
        } else {
            dashboardService.addEntry(alert);
        }
    }
}
```

## Key Insight

> **Alert only on symptoms that require human action.** If the runbook just says "file a bug," it's not actionable. Alert on things that wake you up at 3am, route the rest to dashboards. Review alert volume weekly and prune ruthlessly.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Alerts without runbooks | Don't know what to do | Create runbook per alert |
| No alert prioritization | SEV1 buried in SEV4 | Separate alert tiers |
| Monitoring symptoms, not causes | Too many alerts | Alert on user impact |
| No regular review | Alert debt accumulates | Weekly review and prune |
| Alerting without SLOs | Alert everything | SLO-based alerts first |
