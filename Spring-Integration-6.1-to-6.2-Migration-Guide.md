- [Remove unused `ThreadLocal` from `RedisStoreMessageSource`](#remove-unused-threadlocal-from-redisstoremessagesource)
- [Mail module is upgraded to `org.eclipse.angus:jakarta.mail-2.0.2`](#mail-module-is-upgraded-to-orgeclipseangusjakartamail-202)

## Remove unused `ThreadLocal` from `RedisStoreMessageSource`

The `ThreadLocal<RedisStore> resourceHolder` variable in the `RedisStoreMessageSource` is out of use for a while in favor of `IntegrationResourceHolder` and its `store` attribute.
Public methods `getResource()`, `afterCommit(Object object)`, and `afterRollback(Object object)` were removed altogether since they haven't done any logic since functionality was migrated to `IntegrationResourceHolder`.
See [Redis Store Inbound Channel Adapter](https://docs.spring.io/spring-integration/docs/current/reference/html/redis.html#redis-store-inbound-channel-adapter) documentation for more information.

## Mail module is upgraded to `org.eclipse.angus:jakarta.mail-2.0.2`

The IMAP functionality in Spring Integration has moved to the latest Java Mail implementation with [Eclipse Angus](https://eclipse-ee4j.github.io/angus-mail/).
So, the `com.sun.mail.imap` package has been replaced with `org.eclipse.angus.mail.imap`.