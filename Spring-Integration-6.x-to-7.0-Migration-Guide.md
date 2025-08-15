- [New `DistributedLock` API](#new-distributedlock-api)
- [Removal of deprecated classes from `spring-integration-hazelcast`](#removal-of-deprecated-classes-from-spring-integration-hazelcast)
- [Deprecated JUnit 4 Based Components](#deprecated-junit-4-based-components)
- [Jackson 3 support](#jackson-3-support)
- [`TcpListener.onMessage()` contract](#tcplisteneronmessage-contract)

## New `DistributedLock` API

Spring Integration 7.0 introduces a `DistributedLock` abstraction with a Time-To-Live (TTL) API (for now), allowing lock objects in the target persistent store to be marked as expired if the instances holding the lock become unresponsive. 
This enables other instances to acquire the lock.
With this new abstraction, the `LockRegistry` interface—along with its extensions and implementations—now accepts a generic argument to specify the `Lock` implementation provided by that particular `LockRegistry`. 
For example, the `DefaultLockRegistry` is now defined as:`public final class DefaultLockRegistry implements LockRegistry<Lock>`. 
Similarly, `ZookeeperLockRegistry` is now:
`public class ZookeeperLockRegistry implements ExpirableLockRegistry<Lock>`.
However, `JdbcLockRegistry` and `RedisLockRegistry` are now defined as:
```java
implements ExpirableLockRegistry<DistributedLock>, RenewableLockRegistry<DistributedLock>
```
Therefore, the `obtain()` method in these registries now returns a `DistributedLock` instance, which includes the newly introduced `lock(Duration ttl)` and `tryLock(Duration waitTime, Duration ttl)` methods.

The `RedisLockRegistry` has supported TTL from the beginning via its default expireAfter property. However, with the addition of `lock(Duration ttl)`, TTL can now be specified per lock usage.

The `JdbcLockRegistry`, being RDBMS-based, required changes to the SQL schema. A new `EXPIRED_AFTER `column has been added to the `INT_LOCK` table.
As a result, for existing databases, the following DDL statement must be executed to properly migrate to Spring Integration 7.0:
```sql
ALTER TABLE INT_LOCK ADD EXPIRED_AFTER TIMESTAMP NOT NULL;
```

## Removal of deprecated classes from `spring-integration-hazelcast`

Due to the removal of the CP Subsystem from the open-source edition of Hazelcast, the related Spring Integration classes were deprecated in version 6.5. 
These classes are now fully removed as outdated APIs.
For more information, see the  [[Spring Integration 6.4 to 6.5 Migration Guide]].

## Deprecated JUnit 4 Based Components

The classes in `spring-integration-test-support` module to support JUnit 4 infrastructure, such as `Log4j2LevelAdjuster`, `AbstractRequestResponseScenarioTests`, `LongRunningIntegrationTest` and `SingleRequestResponseScenarioTests`, are now deprecated in favor of respective replacements for JUnit Jupiter.
Their JavaDocs have references to replacements.

## Jackson 3 support

Spring Integration now provides classes and injection points for Jackson 3 support.
Jackson 2 based classes have been deprecated for removal.
See their JavaDocs for migration path.
Some defaults in Jackson 3 are not compatible with Jackson 2.
So, if you find your application not working, consider injecting custom Jackson 3 `ObjectMapper` with respective feature set/unset.
For example, so far we have noticed these discrepancies:

* `WRITE_DATES_AS_TIMESTAMPS(false)` // was true in 2.x
* `WRITE_DURATIONS_AS_TIMESTAMPS(false)` // was true in 2.x
* `ONE_BASED_MONTHS(true)` // was false in 2.x

## `TcpListener.onMessage()` contract

The `TcpListener.onMessage()` has been `boolean` return contract for many years without any use in the framework.
Now the return type has been changed to `void` to simplify contract and all the logic in the framework where this method is involved.