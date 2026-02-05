## `TestUtils.getPropertyValue`
Spring Integration 7.1 has updated the `TestUtils.getPropertyValue()` method to use generic type inference instead of requiring an explicit `Class<T>` parameter.
### What Changed
The three-parameter method signature:
`public static <T> @Nullable T getPropertyValue(Object root, String propertyPath, Class<T> type)`
has been deprecated in favor of the two-parameter generic method:
`public static <T> @Nullable T getPropertyValue(Object root, String propertyPath)`

*Old code (deprecated):*
```
LoadBalancingStrategy strategy = TestUtils.getPropertyValue(channel, "dispatcher.loadBalancingStrategy", LoadBalancingStrategy.class);
Boolean autoStartup = TestUtils.getPropertyValue(adapter, "autoStartup", Boolean.class);
```

*New code (recommended):*

Option 1: Type inference with variable assignment
```
LoadBalancingStrategy strategy = TestUtils.getPropertyValue(channel, "dispatcher.loadBalancingStrategy");
```

Option 2: Explicit generic type parameter (required in some contexts like assertions);
```
assertThat(TestUtils.<LoadBalancingStrategy>getPropertyValue(channel, "dispatcher.loadBalancingStrategy")).isNotNull();
// or if the type is object then you can AssertJ's `assertThatObject`.
assertThatObject(TestUtils.getPropertyValue(adapter, "outputChannel")).isSameAs(autoChannel);

```