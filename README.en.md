

# lzh-1.8-redis-spring-boot-starter

`lzh-1.8-redis-spring-boot-starter` is a Spring Boot-based Redis integration starter designed to simplify the use of Redis in Spring Boot projects. It encapsulates common Redis operations and also provides distributed lock functionality, making it suitable for scenarios requiring high concurrency and distributed processing.

## Features

- **Redis Operation Encapsulation**: Provides rich Redis operation methods through `RedisUtil`, covering data structures such as strings, hashes, lists, sets, and sorted sets.
- **Distributed Lock Support**: Implements an annotation-driven distributed lock mechanism based on Redisson. Distributed locks can be easily achieved using the `@DistributedLock` annotation.
- **Auto-Configuration Support**: Offers auto-configuration classes `RedisConfig` and `RedissonConfig`, simplifying the integration and configuration of Redis and Redisson.
- **Custom Serialization**: Uses `FastJsonRedisSerializer` for Redis key-value serialization and deserialization, improving performance.

## Quick Start

### 1. Add Dependency

Add the following dependency in your `pom.xml`:

```xml
<dependency>
    <groupId>com.lzh</groupId>
    <artifactId>lzh-1.8-redis-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 2. Configure Redis and Redisson

Configure Redis and Redisson parameters in `application.yml` or `application.properties`:

```yaml
spring:
  redis:
    host: localhost
    port: 6379
  redisson:
    enable: true
    timeout: 3000
    retryAttempts: 3
    retryInterval: 1000
```

### 3. Use Redis Utility Class

Inject `RedisUtil` and use its methods to operate Redis:

```java
@Autowired
private RedisUtil redisUtil;

public void exampleUsage() {
    String key = "exampleKey";
    String value = "exampleValue";

    // Set key-value
    redisUtil.set(key, value);

    // Get key-value
    Object result = redisUtil.get(key);
}
```

### 4. Use Distributed Lock

Add the `@DistributedLock` annotation to methods requiring locking:

```java
@Service
public class ExampleService {

    @DistributedLock
    public void lockedMethod() {
        // Business logic
    }
}
```

## Configuration Details

| Configuration | Description |
|---------------|-------------|
| `spring.redis.host` | Redis server address, default is `localhost` |
| `spring.redis.port` | Redis server port, default is `6379` |
| `spring.redisson.enable` | Whether to enable Redisson distributed lock, default is `true` |
| `spring.redisson.timeout` | Redisson client timeout in milliseconds |
| `spring.redisson.retryAttempts` | Redisson client retry attempts |
| `spring.redisson.retryInterval` | Redisson client retry interval in milliseconds |

## Project Structure

- `RedisUtil`: Encapsulates common Redis operations.
- `RedisConfig`: Redis auto-configuration class.
- `RedissonConfig`: Redisson auto-configuration class.
- `RedissonProperties`: Redisson configuration properties class.
- `FastJsonRedisSerializer`: Redis serialization utility class.
- `DistributedLock`: Annotation for distributed locks.
- `DistributedLockAdvice`: Aspect logic for distributed locks.

## Contribution Guide

We welcome contributions to the code and documentation improvements. Please follow these steps:

1. Fork the project.
2. Create a new branch (`git checkout -b feature/new-feature`).
3. Commit your changes (`git commit -am 'Add some feature'`).
4. Push the branch (`git push origin feature/new-feature`).
5. Submit a Pull Request.

## License

This project is licensed under the MIT License. For details, please refer to the [LICENSE](LICENSE) file.