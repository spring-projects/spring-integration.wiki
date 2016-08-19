##  IntegrationMessageHeaderAccessor.CLOSEABLE_RESOURCE value typo

The `closableResource` typo in the `IntegrationMessageHeaderAccessor.CLOSEABLE_RESOURCE` constant value has been fixed to the proper `closeableResource`.
If application doesn't use `IntegrationMessageHeaderAccessor.CLOSEABLE_RESOURCE` to access to an appropriate header, it is recommended to review any `closableResource` typo usage.