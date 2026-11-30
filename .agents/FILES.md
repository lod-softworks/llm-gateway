# Important Files

- `README.md`: human-focused project overview and local setup.
- `REQUIREMENTS.md`: product behavior and acceptance criteria.
- `Lod.LlmGateway.slnx`: API and test projects.
- `src/Lod.LlmGateway.Gateway/Program.cs`: application startup and endpoint registration.
- `src/Lod.LlmGateway.Gateway/appsettings.json`: production-safe configuration shape.
- `src/Lod.LlmGateway.Gateway/Api/DataProtectionExtensions.cs`: Data Protection extension: sets the application name and key folder from `DataProtection:ApplicationName` and `DataProtection:KeysPath`; each is skipped when empty.
- `src/Lod.LlmGateway.Gateway/{Data,Handlers,Models,Services}/OpenAI/ChatCompletions/`: OpenAI contracts, database tables, handlers, services, and telemetry.
- `src/Lod.LlmGateway.Gateway.Tests/`: automated tests.
