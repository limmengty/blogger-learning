# RabbitMQ Dead Letter Queue

## What It Does

A mechanism for handling messages that can't be processed successfully. Failed messages are routed to a DLQ for later inspection, retry, or manual remediation rather than being lost or infinite-retrying.

## Why It Matters

Without DLQ, failed messages create a dilemma:

```
Without DLQ:
Producer → Queue → Consumer → Fails → Message discarded or infinite retry
                              ↓
                    Message lost OR poison message blocking queue

Problem: No visibility into failures, no recovery path
```

With DLQ:
```
With DLQ:
Producer → Queue → Consumer → Fails → [DLX] → Dead Letter Queue
                              ↓
                    Message preserved, not blocking queue
                    Can inspect, retry, or alert
```

## DLQ Configuration

### Queue with DLQ

```yaml
# RabbitMQ policy for DLQ
spring:
  rabbitmq:
    host: localhost
    port: 5672
    virtual-host: /
    username: guest
    password: guest
```

```java
@Configuration
public class RabbitDLQConfig {
    @Bean
    public DirectExchange orderExchange() {
        return ExchangeBuilder.directExchange("order.exchange")
            .durable(true)
            .build();
    }

    @Bean
    public Queue orderQueue() {
        return QueueBuilder.durable("order.queue")
            .withArgument("x-dead-letter-exchange", "order.dlx")
            .withArgument("x-dead-letter-routing-key", "order.dead")
            .withArgument("x-message-ttl", 60000)  # 1 minute TTL before DLQ
            .build();
    }

    @Bean
    public Binding orderBinding() {
        return BindingBuilder.bind(orderQueue())
            .to(orderExchange())
            .with("order.routing.key");
    }

    // Dead Letter Exchange
    @Bean
    public DirectExchange deadLetterExchange() {
        return ExchangeBuilder.directExchange("order.dlx")
            .durable(true)
            .build();
    }

    @Bean
    public Queue deadLetterQueue() {
        return QueueBuilder.durable("order.dead-letter-queue")
            .withArgument("x-dead-letter-exchange", "order.dlx")
            .build();
    }

    @Bean
    public Binding deadLetterBinding() {
        return BindingBuilder.bind(deadLetterQueue())
            .to(deadLetterExchange())
            .with("order.dead");
    }
}
```

## Spring AMQP DLQ Integration

```java
@Service
public class OrderMessageConsumer {
    private final OrderService orderService;
    private final DeadLetterProcessor deadLetterProcessor;

    @RabbitListener(queues = "order.queue")
    public void consumeOrderMessage(OrderMessage message) {
        try {
            orderService.processOrder(message.toOrder());
        } catch (RetryableException e) {
            throw e;  // Re-throw for Spring retry
        } catch (OrderValidationException e) {
            // Non-retryable failure — won't be requeued
            deadLetterProcessor.handleFailedMessage(message, e, "VALIDATION_FAILED");
            throw new MessageRejectedException("Validation failed", e);
        } catch (Exception e) {
            deadLetterProcessor.handleFailedMessage(message, e, "PROCESSING_ERROR");
            throw e;  // Will be DLQ'd by RabbitMQ
        }
    }
}
```

## Retry with DLQ

```java
@Configuration
public class RetryConfig {
    @Bean
    public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
            ConnectionFactory connectionFactory,
            MessageRecoverer messageRecoverer) {

        SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
        factory.setConnectionFactory(connectionFactory);
        factory.setDefaultRequeueRejected(false);  // Don't requeue, send to DLQ

        // Exponential backoff retry
        factory.setAdviceChain(
            RetryInterceptorBuilder
                .stateless()
                .maxAttempts(3)
                .backOffOptions(1000, 2.0, 10000)  // 1s, 2x, max 10s
                .build()
        );

        return factory;
    }
}

@Component
public class MessageRetryHandler implements MessageRecoverer {
    private final MessageParser messageParser;
    private final AlertService alertService;

    @Override
    public void recover(Message message, Throwable cause) {
        String content = new String(message.getBody());
        Map<String, Object> headers = message.getMessageProperties().getHeaders();

        log.error("Message exhausted retries: content={}, cause={}",
            content, cause.getMessage());

        // Send to DLQ — this is called after max retry attempts
        alertService.alert("Message sent to DLQ after {} retries: {}",
            3, cause.getMessage());

        // Rethrow to let RabbitMQ handle DLQ routing
        throw new ImmediateAcknowledgeExceptionPrevention("DLQ routing");
    }
}
```

## DLQ Message Processing

```java
@Service
public class DeadLetterQueueProcessor {
    private final MessageRepository messageRepository;
    private final AlertService alertService;
    private final MetricsRegistry metrics;

    @RabbitListener(queues = "order.dead-letter-queue")
    public void processDLQMessage(Message message, Channel channel,
                                   @Header(Amqp.Headers.DELIVERY_TAG) long tag) {
        Map<String, Object> headers = message.getMessageProperties().getHeaders();
        String content = new String(message.getBody());

        try {
            processDeadMessage(message);
            channel.basicAck(tag, false);  // Acknowledge DLQ message
        } catch (MessageCanRetryException e) {
            // Requeue for retry
            channel.basicNack(tag, false, true);
        } catch (MessageCannotRetryException e) {
            // Move to permanent failure queue or alert
            moveToPermanentFailure(message);
            channel.basicAck(tag, false);
        }
    }

    private void processDeadMessage(Message message) {
        Map<String, Object> headers = message.getMessageProperties().getHeaders();
        String content = new String(message.getBody());

        // Check original exception
        String errorReason = getErrorReason(headers);
        String originalQueue = getOriginalQueue(headers);
        ZonedDateTime failedAt = getFailedAt(headers);

        DeadLetterMessage dlqMessage = DeadLetterMessage.builder()
            .content(content)
            .originalQueue(originalQueue)
            .errorReason(errorReason)
            .failedAt(failedAt)
            .retryCount(getRetryCount(headers))
            .build();

        messageRepository.save(dlqMessage);

        if (isHighPriority(content)) {
            alertService.alertHighPriorityDLQ(dlqMessage);
        }

        metrics.increment("dlq.messages.processed",
            "queue", originalQueue, "result", "stored");
    }
}
```

## Manual Retry from DLQ

```java
@Service
public class DLQRetryService {
    private final RabbitTemplate rabbitTemplate;
    private final MessageRepository messageRepository;

    public int retryMessages(String queueName, int limit) {
        List<DeadLetterMessage> failedMessages =
            messageRepository.findForRetry(queueName, limit);

        int retried = 0;
        for (DeadLetterMessage message : failedMessages) {
            try {
                retryMessage(message);
                messageRepository.markRetried(message.getId());
                retried++;
            } catch (Exception e) {
                log.error("Retry failed for message {}", message.getId(), e);
                messageRepository.markRetryFailed(message.getId(), e.getMessage());
            }
        }

        return retried;
    }

    private void retryMessage(DeadLetterMessage message) {
        // Re-publish to original queue
        rabbitTemplate.send(
            message.getOriginalQueue(),
            MessageBuilder
                .withBody(message.getContent().getBytes())
                .setHeader("x-retry-from-dlq", true)
                .setHeader("x-original-failure", message.getErrorReason())
                .build()
        );
    }
}
```

## TTL-Based Retry Cycle

```java
@Configuration
public class RetryQueueConfig {
    @Bean
    public Queue retryQueue() {
        // Queue with TTL, routes back to main queue after TTL expires
        return QueueBuilder.durable("order.retry-queue")
            .withArgument("x-dead-letter-exchange", "order.exchange")
            .withArgument("x-dead-letter-routing-key", "order.routing.key")
            .withArgument("x-message-ttl", 30000)  // 30s before retry
            .build();
    }

    @RabbitListener(queues = "order.retry-queue")
    public void handleRetry(OrderMessage message) {
        log.info("Retrying message: {}", message);
        orderService.processOrder(message.toOrder());
    }
}
```

## Key Insight

> **DLQ is your safety net, not your retry mechanism.** Use retry for transient failures; use DLQ for permanent failures or messages that have exhausted retries. Always monitor DLQ depth — a growing DLQ means your consumers are failing more than expected.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Discarding failed messages | No visibility, lost business data | Always use DLQ |
| No DLQ monitoring | Accumulating failures unnoticed | Monitor queue depth |
| DLQ without TTL | Poison messages sit forever | Set reasonable TTL |
| Losing original headers | Can't trace failure cause | Preserve headers in DLQ |
| Requeue without dead letter | Infinite retry loop | Limit retries, then DLQ |
