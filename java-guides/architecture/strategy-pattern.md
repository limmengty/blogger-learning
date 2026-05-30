# Strategy Pattern — Swappable Backends

## What It Does

Encapsulates an algorithm or backend implementation behind an interface. Spring injects the `@Primary` implementation by default; users can swap via `@Qualifier` without touching the client code.

## When to Use

- Multiple storage backends: local disk vs S3 vs Azure Blob
- Multiple payment providers: Stripe vs PayPal vs Square
- Multiple notification providers: email vs SMS vs push
- Multiple search engines: ElasticSearch vs MeiliSearch

## Why It Matters

Hardcoding a single implementation creates a migration nightmare. Strategy pattern means adding a new backend = adding a new `@Component`, not rewriting the service layer.

```mermaid
flowchart TB
    subgraph Client["Client (AssetService)"]
        AS[AssetService]
    end

    subgraph Strategy["Strategy Interface"]
        SSI[AssetStorageStrategy]
    end

    subgraph Implementations["Implementations"]
        LOCAL["LocalAssetStorageStrategy<br/>@Primary"]
        S3["S3AssetStorageStrategy"]
        AZURE["AzureBlobStorageStrategy"]
    end

    AS --> SSI
    SSI <|-- LOCAL
    SSI <|-- S3
    SSI <|-- AZURE

    style Client fill:#e3f2fd
    style Strategy fill:#fff9c4
    style Implementations fill:#c8e6c9
```

## Implementation

```java
// Strategy interface
public interface AssetStorageStrategy {
    String writeFileFromBuffer(String fileName, byte[] data);
    byte[] readFileToBuffer(String identifier);
    void deleteFile(String identifier);
    default URL toAbsoluteUrl(String identifier) { return null; }
    default void init() {}
    default void destroy() {}
}

// Implementation 1 — local disk (default)
@Component @Primary
public class LocalAssetStorageStrategy implements AssetStorageStrategy {
    @Value("${app.asset.local.path}") Path basePath;
    @Override
    public String writeFileFromBuffer(String fileName, byte[] data) { /*...*/ }
}

// Implementation 2 — S3
@Component
public class S3AssetStorageStrategy implements AssetStorageStrategy {
    private final AmazonS3 s3Client;
    @Override
    public String writeFileFromBuffer(String fileName, byte[] data) { /*...*/ }
}

// Client — no code changes when backend changes
@Service
public class AssetService {
    private final AssetStorageStrategy storage;

    public String store(String fileName, byte[] data) {
        return storage.writeFileFromBuffer(fileName, data);
    }
}
```

## Switching Implementations

```java
// Method-level qualifier override
@Qualifier("s3AssetStorageStrategy")
private final AssetStorageStrategy storage;

// Constructor injection with qualifier
public AssetService(@Qualifier("s3AssetStorageStrategy") AssetStorageStrategy storage) {
    this.storage = storage;
}
```

## Key Insight

> Add new backend by creating new `@Component`. No code changes to `AssetService`. The client remains unaware of which implementation it uses.

## Comparison: Strategy vs Template Method

| Aspect | Strategy | Template Method |
|--------|----------|-----------------|
| Extension | Composition (has-a) | Inheritance (is-a) |
| Runtime switch | Yes — inject different impl | Compile-time fixed |
| Single class | Can hold multiple strategies | One class per variation |
| Use when | Backend may change at runtime | Algorithm steps are fixed |

## Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|---------|
| No `@Primary` bean | `NoUniqueBeanDefinitionException` if multiple implementations | Mark one `@Primary` |
| Strategy has state | Switching mid-request breaks consistency | Keep strategies stateless |
| Inconsistent interfaces | New method requires updating all implementations | Use default methods for optional methods |
