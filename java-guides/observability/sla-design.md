# SLA Design

## What It Does

Defines contractual service level objectives that specify expected availability, performance, and reliability targets. Provides quantitative guarantees that feed into SLOs and error budgets.

## Why It Matters

Without SLA, you don't know if you're meeting expectations:

```
Without SLA:
Customer: "Your service was down for 2 hours!"
Vendor: "Define 'down'... we thought it was OK"
       → Disputes, lost trust, lost customers

With SLA:
Customer: "You violated the SLA - we got less than 99.9% uptime"
Vendor: "You're right, credit of $X applies per contract"
       → Clear expectations, mutual understanding
```

## SLA Components

```yaml
# SLA Document Structure
service: Order Management API
owner: Platform Team
effective_date: 2024-01-01
review_date: 2024-06-30

availability:
  objective: 99.9%
  measurement: "Per-month, excluding planned maintenance"
  exclusions:
    - Planned maintenance (up to 4 hours/month with 48h notice)
    - Force majeure events
    - Customer-caused outages

performance:
  p95_latency:
    objective: < 200ms
    measurement: "Over 5-minute windows"
  p99_latency:
    objective: < 500ms
    measurement: "Over 5-minute windows"
  throughput:
    objective: "> 1000 requests/second"

reliability:
  error_rate:
    objective: < 0.1%
    measurement: "5xx errors / total requests"
  recovery_time:
    objective: < 15 minutes MTTR
```

## SLO Implementation

```java
@Service
public class SloMonitor {
    private final MeterRegistry registry;
    private final Clock clock;

    public void recordAvailabilityWindow(AvailabilityWindow window) {
        Timer.builder("slo.availability.window")
            .tag("slo", "availability.99.9")
            .tag("status", window.isCompliant() ? "ok" : "breached")
            .register(registry)
            .record(window.duration());
    }

    @Scheduled(fixedRate = 60000)
    public void checkSloCompliance() {
        List<SloStatus> statuses = sloService.getCurrentStatuses();

        for (SloStatus status : statuses) {
            if (status.isBreached()) {
                sloAlertService.alertSloBreach(status);
            }
        }
    }
}

public class AvailabilityWindow {
    private final Instant start;
    private final Instant end;
    private final Duration downtime;
    private final Duration totalTime;
    private final List<Outage> outages;

    public boolean isCompliant() {
        Duration uptime = totalTime.minus(downtime);
        double availabilityPercent = (uptime.toMinutes() * 100.0) / totalTime.toMinutes();
        return availabilityPercent >= 99.9;
    }

    public Duration getDowntime() {
        return downtime;
    }
}
```

## Error Budget

```java
@Service
public class ErrorBudgetService {
    private final SloRepository sloRepository;
    private final MeterRegistry registry;

    public ErrorBudget calculateBudget(UUID sloId) {
        SLO slo = sloRepository.findById(sloId);
        Instant windowStart = slo.getWindowStart();

        // Calculate allowable error budget
        // 99.9% over 30 days = 43.8 minutes downtime allowed
        long totalSeconds = Duration.between(windowStart, Instant.now()).getSeconds();
        long allowedErrorSeconds = (long) (totalSeconds * (1 - slo.getTarget()));

        // Calculate actual error consumption
        long actualErrorSeconds = calculateActualErrors(slo, windowStart);

        return new ErrorBudget(
            slo.getName(),
            slo.getTarget(),
            allowedErrorSeconds,
            actualErrorSeconds,
            allowedErrorSeconds - actualErrorSeconds,
            ((double) actualErrorSeconds / allowedErrorSeconds)
        );
    }

    public boolean canaryPromotionAllowed(UUID sloId, int riskPercent) {
        ErrorBudget budget = calculateBudget(sloId);
        double budgetConsumed = budget.consumedPercent();
        double riskBudget = budget.totalBudget() * (riskPercent / 100.0);

        return budgetConsumed + riskBudget < 1.0;
    }
}
```

## SLA Dashboard

```java
@Service
public class SlaDashboardService {
    private final SloRepository sloRepository;

    public List<SlaTile> getSlaTiles() {
        List<SLO> slos = sloRepository.findAllActive();

        return slos.stream()
            .map(this::buildTile)
            .toList();
    }

    private SlaTile buildTile(SLO slo) {
        ErrorBudget budget = errorBudgetService.calculateBudget(slo.getId());
        List<Outage> currentOutages = getCurrentOutages(slo.getId());

        return new SlaTile(
            slo.getName(),
            slo.getTarget(),
            budget.remainingMinutes(),
            budget.consumedPercent() * 100,
            currentOutages.isEmpty() ? null : currentOutages.get(0),
            slo.isHealthy() ? Status.HEALTHY :
                sla.getBudget().consumedPercent() > 0.8 ? Status.WARNING : Status.CRITICAL
        );
    }
}
```

## Key Insight

> **SLA defines commitment, SLO measures progress toward it, SLI is the actual measurement.** If your SLO says 99.9% and you're consistently hitting 99.95%, you've built error budget that allows risk-taking for new features. SLAs should be achievable — unrealistic SLAs destroy trust.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| SLA tighter than SLO | Impossible to maintain | SLA ≤ SLO |
| No error budget tracking | No risk-taking visibility | Track budget consumption |
| Ignoring SLA breaches | Trust erosion | Automatic credits/communication |
| SLA without measurement | Disputes | Clear measurement methodology |
