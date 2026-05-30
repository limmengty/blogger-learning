# Event Loop Optimization

## What It Does

Optimizes the single-threaded event loop in reactive applications (Netty, Vert.x) to prevent blocking operations from stalling all concurrent connections.

## Why It Matters

```mermaid
flowchart TB
    subgraph Problem["X Event Loop (Single Thread)"]
        EL1[Event Loop]
        E1[event 1 fast] --> R1[response]
        E2[event 2 blocking] -->|blocks ALL| R2[response]
        E3[event 3 fast] --> R3[response]
        E2 -.->|X blocked| E1
        E2 -.->|X blocked| E3
    end

    subgraph Solution["Check With Optimization"]
        EL2[Event Loop<br/>fast only]
        WP[Worker Pool<br/>blocking ops]
        E21[event 1] --> R21
        E22[event 2] --> WP --> R22
        E23[event 3] --> R23
    end

    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

## Netty Event Loop Configuration

```java
@Configuration
public class NettyEventLoopConfig {

    @Bean
    public EventLoopGroup bossGroup() {
        return new NioEventLoopGroup(1); // Accept loop (1 is usually enough)
    }

    @Bean
    public EventLoopGroup workerGroup() {
        return new NioEventLoopGroup(
            Runtime.getRuntime().availableProcessors() * 2,
            new DefaultThreadFactory("worker")
        );
    }

    @Bean
    public ServerBootstrap serverBootstrap(
            EventLoopGroup bossGroup,
            EventLoopGroup workerGroup) {

        return new ServerBootstrap()
            .group(bossGroup, workerGroup)
            .channel(NioServerSocketChannel.class)
            .childHandler(new ChannelInitializer<SocketChannel>() {
                @Override
                protected void initChannel(SocketChannel ch) {
                    ch.pipeline()
                        .addLast("codec", new HttpServerCodec())
                        .addLast("handler", new OrderHandler());
                }
            })
            .option(ChannelOption.SO_BACKLOG, 1024)
            .childOption(ChannelOption.TCP_NODELAY, true)
            .childOption(ChannelOption.SO_KEEPALIVE, true);
    }
}
```

## Blocking Operations Detection

```java
// Detect blocking operations in event loop
@Component
public class BlockingOperationDetector {

    @PostConstruct
    public void checkEventLoop() {
        EventExecutor executor = new SingleThreadEventExecutor(
            new DefaultEventExecutorChooserFactory(),
            new DefaultThreadFactory("test"),
            true
        ) {};

        executor.submit(() -> {
            long start = System.nanoTime();
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            long elapsed = System.nanoTime() - start;
            // If > 100ms, event loop is blocked
        });
    }
}
```

## Offloading Blocking Work

```java
@Service
public class OrderEventHandler {

    private final EventExecutor blockingTaskExecutor;

    public OrderEventHandler() {
        // Dedicated thread pool for blocking operations
        this.blockingTaskExecutor = new DefaultEventExecutorGroup(4)
            .next();
    }

    @ChannelHandler.Sharable
    public class OrderChannelHandler extends ChannelInboundHandlerAdapter {

        @Override
        public void channelRead(ChannelHandlerContext ctx, Object msg) {
            if (msg instanceof OrderRequest request) {
                if (isBlockingOperation(request)) {
                    // Offload to worker pool
                    blockingTaskExecutor.submit(() -> processOrder(request));
                } else {
                    // Fast path - stay in event loop
                    processOrderFast(ctx, request);
                }
            }
        }

        private boolean isBlockingOperation(OrderRequest request) {
            return request.getType() == OrderType.BULK_IMPORT
                || request.getType() == OrderType.ANALYSIS;
        }
    }
}
```

## Virtual Threads (Project Loom) with Netty

```java
@Configuration
public class VirtualThreadConfig {

    @Bean
    public EventLoopGroup virtualThreadGroup() {
        // Use virtual threads for handling blocking operations
        return new VirtualizedEventLoopGroup(
            VirtualThreadPerTaskExecutor::new,
            Runtime.getRuntime().availableProcessors() * 2
        );
    }
}

// Using virtual threads in Spring WebFlux
@Bean
public ExecutorService virtualThreadExecutor() {
    return Executors.newVirtualThreadPerTaskExecutor();
}
```

## Key Insight

> The event loop is precious — it runs for ALL connections. Any blocking operation (Thread.sleep, synchronous DB calls, file I/O) blocks every other request on that loop. Profile your handlers and offload anything that might take >1ms to a separate executor.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| Sync DB call in event loop | Blocks all requests | Use async DB (R2DBC, WebClient) |
| Thread.sleep in handler | Event loop starvation | Schedule with delayed task |
| File I/O in handler | Blocking I/O | Use async file library (nio) |
| CPU-intensive work in loop | No parallelism for other requests | Move to dedicated thread pool |
| Large allocations in loop | GC pressure, latency spikes | Pool objects, limit size |