# Alert Fatigue Prevention

## What It Does

Structures alerting to maximize signal (actionable alerts) while minimizing noise (non-actionable, repetitive alerts) to prevent teams from ignoring or missing critical alerts.

## Why It Matters

```
Alert Fatigue Cycle:
Too many alerts → Ignore alerts → Miss critical alert → Outage → Postmortem
                  ↑
            Team conditioned to ignore
```

## Alert Hierarchy

```java
public enum AlertSeverity {
    CRITICAL,   // PagerDuty wake-up, immediate action required
    WARNING,    // Slack notification, investigate within hours
    INFO        // Log only, no notification
}
```

## Alerting Rules

```yaml
# Prometheus alert rules
groups:
  - name: order-service
    rules:
      # CRITICAL - PagerDuty
      - alert: OrderServiceDown
        expr: up{job="order-service"} == 0
        for: 1m
        labels:
          severity: critical
          team: order-platform
        annotations:
          summary: "Order service is down"
          runbook: "https://runbooks.internal/order-service-down"

      # WARNING - Slack
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Error rate above 5%"

      # INFO - No alert, dashboard only
      - record: job:http_requests_total:rate5m
        expr: sum(rate(http_requests_total[5m])) by (job)
```

## SLO-Based Alerts

```java
@Service
public class SloAlertingService {

    public boolean shouldAlert(SloMetrics metrics) {
        // Error budget remaining
        double budgetRemaining = calculateBudgetRemaining(metrics);

        // Alert when budget is critically low
        if (budgetRemaining < 0.10) {  // Less than 10% budget
            return true;  // CRITICAL alert
        }

        if (budgetRemaining < 0.25) {  // Less than 25% budget
            return true;  // WARNING alert
        }

        return false;
    }

    private double calculateBudgetRemaining(SloMetrics metrics) {
        double totalBudget = metrics.getErrorBudget();
        double consumedBudget = metrics.getErrorsInWindow();
        return (totalBudget - consumedBudget) / totalBudget;
    }
}
```

## Alert Annotations and Routing

```yaml
# alertmanager config
route:
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: default
  routes:
    - match:
        severity: critical
      receiver: pagerduty
      continue: true
    - match:
        severity: warning
      receiver: slack-order-alerts
    - match:
        team: order-platform
      receiver: slack-order-platform
```

## Key Insight

> Alert on symptoms (service is down, error rate is high), not causes (database connections are 80). Let multiple causes lead to one symptom alert to reduce noise. Every alert should have a runbook.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Alert on causes not symptoms | Too many alerts | Aggregate causes to symptom alerts |
| No runbook link | On-call doesn't know what to do | Require runbook in alert annotation |
| No severity hierarchy | All alerts wake people up | CRITICAL for PagerDuty, WARNING for Slack |
| No deduplication | Same alert fires repeatedly | Use grouping and repeat_interval |
| Alerting without SLO context | Alert fires even when SLO is met | Alert on error budget exhaustion |