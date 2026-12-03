# Important Files

- `README.md`: human-focused project overview and local setup.
- `REQUIREMENTS.md`: product behavior and acceptance criteria.
- `Lod.LlmGateway.slnx`: API and test projects.
- `src/Lod.LlmGateway.Gateway/Program.cs`: application startup and endpoint registration.
- `src/Lod.LlmGateway.Gateway/appsettings.json`: production-safe configuration shape.
- `src/Lod.LlmGateway.Gateway/Api/DataProtectionExtensions.cs`: Data Protection extension: sets the application name passed by the host and stores keys in `DataProtection:KeysPath` when it is set.
- `src/Lod.LlmGateway.Gateway/Api/ForwardedHeadersConfigurationExtensions.cs`: `AddConfiguredForwardedHeaders()`: accepts X-Forwarded-For and X-Forwarded-Proto only from loopback and the CIDRs in `ForwardedHeaders:TrustedNetworks`; invalid CIDRs stop startup.
- `src/Lod.LlmGateway.Gateway/{Data,Handlers,Models,Services}/OpenAI/ChatCompletions/`: OpenAI contracts, database tables, handlers, services, and telemetry.
- `src/Lod.LlmGateway.Gateway.Tests/`: automated tests.
