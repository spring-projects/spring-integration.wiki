## Table of Contents

- [Deprecated ChannelInterceptorAware](#deprecated-channelinterceptoraware)

## Deprecated ChannelInterceptorAware

The `ChannelInterceptorAware` has been deprecated in favor of `org.springframework.messaging.support.InterceptableChannel` with exact functionality.
A `protected AbstractMessageChannel.getInterceptors()` method to obtain an internal `AbstractMessageChannel.ChannelInterceptorList` has been renamed to the `getIChannelInterceptorList()` since it clashes with the `InterceptableChannel.getInterceptors()` and they have a different return types.
The `VetoCapableInterceptor.shouldIntercept()` signature has been changed to accept an `InterceptableChannel` already.