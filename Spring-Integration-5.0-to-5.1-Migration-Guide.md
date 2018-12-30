## Table of Contents

- [Class and Package Tangles](#classes-and-package-tangles)
- [IntegrationFlowContext](#integrationflowcontext)
- [Dispatcher Exceptions](#dispatcher-exceptions)
- [Integration Evaluation Context Bean](#integration-evaluation-context-bean)
- [Gemfire Module](#gemfire-module)
- [AMQP contentType Header Mapping](#amqp-contenttype-header-mapping)
- [Aggregator Changes](#aggregator-changes)
- [@Publisher annotation processing](#publisher-annotation-processing)
- [Streaming Remote File Source Comparators](#streaming-remote-file-source-comparators)
- [GenericHandler and MessageHeaders](#generichandler-and-messageheaders)
- [Twitter Support](#twitter-support)

## Class and Package Tangles

- move `StaticMessageHeaderAccessor` to root `integration` package
- move acknowledgment related classes to a new `acks` package
- move `MMIH` to `handler.support`, alongside argument resolvers, also `HandlerMethodArgumentResolversHolder`
- move `ErrorMessagePublisher` to `core`
- move `PatternMatchUtils` to `support.utils`
- move `MessageSourceManagement` to `support.management`
- remove direct reference to `MicrometerMetricsCapter` from `IntegrationManagementSupport`
- add new class `MetricsCaptorLoader`
- move `OperationsCallback` to inner interface in `RemoteFileOperations`
- move `HttpContextUtils` to `config`
- move `IntegrationManagementConfigurer` from `management` to `config`
- make `graph` a top-level package
- move classes from `config.dsl` package to `dsl` one
- rename core `event` package to `events`

## IntegrationFlowContext

The `IntegrationFlowContext` is now an interface and `IntegrationFlowRegistration` is an inner interface of the `IntegrationFlowContext`.

## Dispatcher Exceptions

Exceptions caught and re-thrown by `AbstractDispatcher` are now more consistent:

- A `MessagingException` of any kind, with a `failedMessage` property, is re-thrown unchanged
- All other exceptions are wrapped in a `MessageDeliveryException` with the `failedMessage` property set

Previously:

- A `MessagingException` of any kind, with a `failedMessage` property, was re-thrown unchanged
- A `MessagingException`, with no `failedMessage` property, was wrapped in a `MessagingException` with the `failedMessage` property set
- Other `RuntimeException` s were re-thrown unchanged
- Checked exceptions were wrapped in a `MessageDeliveryException` with the `failedMessage` property set

## Integration Evaluation Context Bean

An `integrationSimpleEvaluationContext` bean for the `SimpleEvaluationContext` is now registered along with the `integrationEvaluationContext` bean for the `StandardEvaluationContext`. Therefore an injection for the `EvaluationContext` should be reconsidered for the appropriate bean to use.

## Gemfire Module

Right now this module is based on the Open Source [Spring Data for Apache Geode](https://github.com/spring-projects/spring-data-geode) project as transitive dependency. 
To switch to the commercial Pivotal GemFire based [Spring Data for Pivotal GemFire](https://projects.spring.io/spring-data-gemfire/), exclude `spring-data-geode` from dependencies and add `spring-data-gemfire`:

````xml
<dependency>
    <groupId>org.springframework.integration</groupId>
    <artifactId>spring-integration-gemfire</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-geode</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.springframework.data</groupId>
    <artifactId>spring-data-gemfire</artifactId>
</dependency>
````

## AMQP contentType Header Mapping

The `contentType` header is no longer incorrectly mapped as an entry in the `MessageProperties.headers` map; it is only mapped to the `MessageProperties.contentType` property (which is represented as `content_type` in RabbitMQ).
Previously the header was mapped in both places.

## Aggregator Changes

Now a negative `groupTimeout` results in the immediate group expiration functionality without any scheduling.
Only the `null` result of the `groupTimeout` calculation is treated as like "do nothing" for the current message to process.

Now an `AbstractCorrelatingMessageHandler` performs a `MessageBuilder.popSequenceDetails()` message headers modification for the proper splitter-aggregator scenario with several nested levels. 
This functionality can be controlled by a new `popSequence` `boolean` property, so the `MessageBuilder.popSequenceDetails()` can be disabled in some scenarios when correlation details have not been populated by the standard splitter, for example.
Also an `AbstractAggregatingMessageGroupProcessor` returns now an `AbstractIntegrationMessageBuilder` instead of the whole `Message` for optimization.

## @Publisher annotation processing

Now to enable a `@Publisher` annotation AOP proxying, the `@EnablePublisher` must be declared on some `@Configuration` class.
The work which is done by the `PublisherAnnotationBeanPostProcessor` to scan classes for the `@Publisher` annotation is too heavy, so the Framework doesn't register it by default any more.
With the XML configuration, for the same purpose, the `<int:enable-publisher>` sub-element must be declared on the `<int:annotation-config>`.

## Streaming Remote File Source Comparators

`Comparator`s used to sort remote file lists for streaming inbound channel adapters are now applied to the raw object representing the remote file, rather than an `AbstractFileInfo` object.
e.g. for FTP, use `Comparator<FTPFile>` and for SFTP, use `Comparator<LsEntry>`.

## GenericHandler and MessageHeaders

The `GenericHandler.handle()` now expects a `MessageHeaders` type for the second argument instead of plain `Map<String, Object>`.
This is to provide a better end-user experience, especially for type-safe header retrieval.
Existing lambdas in the  Java DSL's `.handle()` are fully compatible, but need recompilation for the new `GenericHandler` byte code.
Only direct `GenericHandler` interface implementations have to be changed accordingly for the new API.

## Twitter Support

Since Spring Social project is heading to its [End of Life](https://spring.io/blog/2018/07/03/spring-social-end-of-life-announcement), we have moved the `spring-integration-twitter` module to a separate project under [Spring Integration Extensions](https://github.com/spring-projects/spring-integration-extensions) umbrella and now it is available as a separate artifact `org.springframework.integration:spring-integration-social-twitter:1.0.0.RELEASE`.