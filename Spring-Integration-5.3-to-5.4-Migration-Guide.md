## Table of Contents

- [Java DSL changes](#java-dsl-changes)

## Java DSL changes

The `IntegrationFlows.from(Supplier<T>)` has been replaced with the `IntegrationFlows.fromSupplier(Supplier<T>)` since the `IntegrationFlows.from(MessageSource<?>)` has the same semantics and doesn't compile on Java 14.