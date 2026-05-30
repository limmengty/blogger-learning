# Claim Check Pattern

## What It Does

Stores large message payloads in external storage (S3, Blob Store) and transmits only a reference (claim check) through the messaging system, reducing message size and broker load.

## Why It Matters

```
Without Claim Check:
Message with 10MB payload → Message Broker → All consumers download 10MB
                                    ↓
                         Broker storage grows
                         Network transfer high

With Claim Check:
Message with 10MB payload → Store in S3 → Send claim check (1KB) → Broker → Consumer
                                    ↓                              ↓
                             S3 stores payload          Consumer fetches from S3
```

## Implementation

### Claim Check Service

```java
@Service
@RequiredArgsConstructor
public class ClaimCheckService {
    private final S3Client s3Client;
    private final String bucketName = "message-payloads";

    public String store(Object payload) {
        String claimId = UUID.randomUUID().toString();
        String key = "payloads/" + claimId;

        try {
            s3Client.putObject(
                PutObjectRequest.builder()
                    .bucket(bucketName)
                    .key(key)
                    .build(),
                RequestBody.fromBytes(serialize(payload))
            );
            return claimId;
        } catch (Exception e) {
            throw new RuntimeException("Failed to store payload", e);
        }
    }

    public <T> T retrieve(String claimId, Class<T> type) {
        String key = "payloads/" + claimId;

        try {
            S3Object object = s3Client.getObject(
                GetObjectRequest.builder()
                    .bucket(bucketName)
                    .key(key)
                    .build()
            );
            return deserialize(object.readAllBytes(), type);
        } catch (Exception e) {
            throw new RuntimeException("Failed to retrieve payload", e);
        }
    }
}
```

### Message with Claim Check

```java
public record OrderReportMessage(
    String claimCheckId,
    String reportType,
    Instant generatedAt
) implements ExternalizableMessage {}

@Service
@RequiredArgsConstructor
public class ReportGenerationService {

    private final ClaimCheckService claimCheck;
    private final KafkaTemplate<String, OrderReportMessage> kafkaTemplate;

    public void generateReport(ReportRequest request) {
        // Generate report (potentially large)
        OrderReport report = generateLargeReport(request);

        // Store payload externally
        String claimCheckId = claimCheck.store(report);

        // Send message with only claim check
        OrderReportMessage message = new OrderReportMessage(
            claimCheckId,
            request.getType(),
            Instant.now()
        );

        kafkaTemplate.send("order-reports", request.getCustomerId().toString(), message);
    }
}

@Service
@RequiredArgsConstructor
public class ReportProcessingService {

    private final ClaimCheckService claimCheck;

    @KafkaListener(topics = "order-reports")
    public void processReport(OrderReportMessage message) {
        // Retrieve actual payload using claim check
        OrderReport report = claimCheck.retrieve(message.claimCheckId(), OrderReport.class);

        // Process report
        process(report);
    }
}
```

### TTL and Cleanup

```java
@Service
@RequiredArgsConstructor
public class PayloadCleanupService {

    private final S3Client s3Client;
    private final String bucketName;

    @Scheduled(fixedRate = 3600000) // Every hour
    public void cleanupExpiredPayloads() {
        Instant cutoff = Instant.now().minus(7, ChronoUnit.DAYS);

        ListObjectsV2Request request = ListObjectsV2Request.builder()
            .bucket(bucketName)
            .prefix("payloads/")
            .build();

        s3Client.listObjectsV2Paginator(request)
            .contents()
            .filter(obj -> obj.lastModified().isBefore(cutoff))
            .forEach(obj -> {
                s3Client.deleteObject(DeleteObjectRequest.builder()
                    .bucket(bucketName)
                    .key(obj.key())
                    .build());
            });
    }
}
```

## Key Insight

> Claim check is a space-time tradeoff — you save broker storage and network bandwidth at the cost of an additional S3 roundtrip. Use for messages over 1MB or when broker costs become significant.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Storing sensitive data in claim check | Data in external store | Encrypt or don't use for sensitive payloads |
| No TTL on stored payloads | Storage grows unbounded | Implement cleanup job |
| Claim check retrieval failure | Message processing fails | Implement retry with backoff |
| Small payloads use claim check | Unnecessary complexity | Only use for payloads > 1MB |