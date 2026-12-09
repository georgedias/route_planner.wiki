# Public API access architecture

<img width="678" height="565" alt="image" src="https://github.com/user-attachments/assets/df1259a3-b45c-471f-859e-b5e38465949c" />


## Endpoint access classification

|Endpoint | Access requirement
|-- | --
|/ | Public
|/healthz | Public — generic hosting health check
|/api/v1/health | Public — application health
|/api/v1/rest-stops/search | Public — rate limited
|/api/v1/integrations/ridewithgps/connect | Public — rate limited
|/api/v1/integrations/ridewithgps/callback | Valid OAuth state and authorization code
|/api/v1/integrations/ridewithgps/status | Session status check
|/api/v1/integrations/ridewithgps/identity | Valid session for account information
|/api/v1/integrations/ridewithgps/routes | Valid OAuth session
|/api/v1/integrations/ridewithgps/routes/:id | Valid OAuth session
|/api/v1/integrations/ridewithgps/disconnect | Trusted origin and request marker; session used for revocation

### The application configures CORS using an explicit origin list:
```typescript
app.enableCors({
  origin: webOrigin.split(',').map((origin) => origin.trim()),
  credentials: true
})
```

Control | Assessment
-- | --
Configured origin allowlist | Implemented
Credentialed browser requests | Supported
Unrestricted wildcard origin | Not hardcoded
OAuth disconnect origin validation | Implemented
Production same-origin deployment | Established
Runtime origin configuration validation | Improvement opportunity

### The production configuration is:
```typescript
WEB_ORIGIN=https://endurance-route-planner.onrender.com
```

### API input validation and resource protection
The NestJS application implements a global validation pipe:
```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true
  })
)
```
This provides validation and transformation for endpoints using appropriately decorated DTO classes. It does not automatically validate TypeScript interfaces at runtime.