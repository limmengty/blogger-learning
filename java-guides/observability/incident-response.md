# Incident Response Playbook

## What It Does

Structured procedures for responding to production incidents — from detection through resolution and post-mortem. Reduces time-to-resolution and prevents repeated issues.

## Why It Matters

Without a playbook, incidents escalate unnecessarily:

```
Without Incident Response:
Incident occurs → Panic → Who handles this? → Try random things
              → Things get worse → More people involved
              → No communication → No learning

With Incident Response:
Incident occurs → Signal P1 → Incident commander assigned
               → Runbook followed → Scope identified
               → Communication → Progress updates
               → Resolved → Post-mortem → Learning captured
```

## Incident Severity Levels

```yaml
SEV1 (Critical): Complete service outage affecting all users
  Response: Immediate, all-hands
  Communication: Every 15 min to stakeholders
  Resolution target: 1 hour

SEV2 (High): Major feature unavailable or severe degradation
  Response: Within 15 minutes
  Communication: Every 30 min to stakeholders
  Resolution target: 4 hours

SEV3 (Medium): Minor feature degraded, workaround available
  Response: Within 1 hour
  Communication: Hourly status updates
  Resolution target: 24 hours

SEV4 (Low): Cosmetic issues, minimal impact
  Response: Next business day
  Communication: Daily updates
  Resolution target: 1 week
```

## Incident Commander Role

```java
@Service
public class IncidentService {
    private final OnCallService onCallService;
    private final NotificationService notificationService;
    private final IncidentRepository incidentRepository;

    @Transactional
    public Incident declareIncident(IncidentDeclaration declaration) {
        Incident incident = new Incident();
        incident.setId(UUID.randomUUID());
        incident.setSeverity(declaration.severity());
        incident.setTitle(declaration.title());
        incident.setDescription(declaration.description());
        incident.setStatus(IncidentStatus.DECLARED);
        incident.setDeclaredAt(Instant.now());
        incident.setCommander(onCallService.getCurrentCommander());

        incidentRepository.save(incident);

        // Notify stakeholders
        notificationService.notifyIncidentDeclared(incident);

        return incident;
    }

    public void escalate(Incident incident, Severity newSeverity) {
        Severity oldSeverity = incident.getSeverity();
        incident.setSeverity(newSeverity);
        incidentRepository.save(incident);

        if (newSeverity.immediatelyHigherThan(oldSeverity)) {
            notificationService.notifyEscalation(incident, oldSeverity, newSeverity);
        }
    }
}
```

## Runbook Execution

```java
@Service
public class RunbookService {
    private final RunbookRepository runbookRepository;

    public RunbookExecutor execute(Runbook runbook, Incident incident) {
        RunbookExecutor executor = new RunbookExecutor(runbook, incident);

        log.info("Executing runbook {} for incident {}",
            runbook.getName(), incident.getId());

        for (RunbookStep step : runbook.getSteps()) {
            try {
                log.info("Executing step: {}", step.getDescription());
                step.getAction().execute();
                executor.recordStepCompletion(step);
            } catch (Exception e) {
                log.error("Step {} failed: {}", step.getDescription(), e.getMessage());
                executor.recordStepFailure(step, e);

                if (!step.isCritical()) {
                    executor.continueNextStep();
                } else {
                    throw new RunbookStepException(step, e);
                }
            }
        }

        return executor;
    }
}

@Component
public class HighCpuRunbook {
    // EC2 High CPU
    @Bean
    public Runbook highCpuRunbook(
            ScaledOutService scalingService,
            MetricsService metrics) {

        Runbook runbook = new Runbook("High CPU Utilization");
        runbook.addStep(new RunbookStep(
            "Check current CPU utilization",
            () -> {
                double cpu = metrics.getCpuUtilization();
                log.info("Current CPU: {}%", cpu);
                return cpu > 80;
            },
            true
        ));

        runbook.addStep(new RunbookStep(
            "Check for running scaling processes",
            () -> scalingService.isScalingInProgress(),
            false
        ));

        runbook.addStep(new RunbookStep(
            "If scaling not in progress: scale out application",
            () -> scalingService.scaleOut(2),
            true
        ));

        return runbook;
    }
}
```

## Communication Templates

```java
@Service
public class IncidentCommunication {
    private final NotificationService notificationService;
    private final IncidentRepository incidentRepository;

    public void updateStakeholders(UUID incidentId, String update) {
        Incident incident = incidentRepository.findById(incidentId)
            .orElseThrow(() -> new IncidentNotFoundException(incidentId));

        IncidentUpdate updateRecord = new IncidentUpdate();
        updateRecord.setId(UUID.randomUUID());
        updateRecord.setIncidentId(incidentId);
        updateRecord.setUpdate(update);
        updateRecord.setTimestamp(Instant.now());

        incident.addUpdate(updateRecord);
        incidentRepository.save(incident);

        String message = formatStatusUpdate(incident, update);
        notificationService.sendStatusUpdate(message, incident.getSeverity());
    }

    private String formatStatusUpdate(Incident incident, String update) {
        Instant duration = Duration.between(incident.getDeclaredAt(), Instant.now());
        return String.format("""
            [INCIDENT %s] %s - %s
            Duration: %s
            Status: %s
            Update: %s
            """,
            incident.getId(),
            incident.getSeverity(),
            incident.getTitle(),
            formatDuration(duration),
            incident.getStatus(),
            update
        );
    }
}
```

## Post-Mortem Process

```java
@Service
public class PostMortemService {
    private final PostMortemRepository repository;

    @Transactional
    public PostMortem createPostMortem(UUID incidentId, User author) {
        Incident incident = incidentService.findById(incidentId)
            .orElseThrow(() -> new IncidentNotFoundException(incidentId));

        PostMortem pm = new PostMortem();
        pm.setId(UUID.randomUUID());
        pm.setIncident(incident);
        pm.setAuthor(author);
        pm.setStatus(PostMortemStatus.DRAFT);
        pm.setCreatedAt(Instant.now());

        return repository.save(pm);
    }

    public void publishPostMortem(UUID postMortemId) {
        PostMortem pm = repository.findById(postMortemId)
            .orElseThrow(() -> new PostMortemNotFoundException(postMortemId));

        // Validate completeness
        if (pm.getTimeline() == null || pm.getTimeline().isEmpty()) {
            throw new IllegalStateException("Cannot publish without timeline");
        }
        if (pm.getRootCause() == null) {
            throw new IllegalStateException("Cannot publish without root cause");
        }
        if (pm.getActionItems() == null || pm.getActionItems().isEmpty()) {
            throw new IllegalStateException("Cannot publish without action items");
        }

        pm.setStatus(PostMortemStatus.PUBLISHED);
        repository.save(pm);

        // Notify stakeholders
        notificationService.notifyPostMortemPublished(pm);
    }
}

public record PostMortemTemplate(
    UUID incidentId,
    String summary,           // What happened
    String impact,            // Who was affected, duration
    String timeline,          // When events occurred
    String rootCause,        // Why it happened
    List<WhyAnalysis> why5,   // 5 why analysis
    List<ActionItem> actionItems,
    List<Lesson> lessons      // What we learned
) {}
```

## Key Insight

> **Incident response is a skill that improves with practice.** Run tabletop exercises quarterly. The faster your incident response, the less impact. Every incident should result in at least one action item — if it doesn't, you're not learning.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| No incident commander | Chaotic response | Assign IC immediately |
| Poor communication updates | Stakeholder frustration | Regular updates every 15/30 min |
| No runbooks | Reinventing wheel | Document common scenarios |
| Skipping post-mortem | Repeated incidents | Blameless post-mortem required |
| Blame culture | Incidents hidden | Blameless culture, focus on systems |
