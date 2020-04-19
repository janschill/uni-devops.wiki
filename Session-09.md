# Session 09

## Start Monitoring Each Others SLA

We implemented our own Gem called Stalker. It can be configured to hit multiple website in a given frequency. This allows us to deploy it to our server and then run it. It requests to the given websites and logs the returned HTTP status code and the response time. These log files will allow us to verify the stated SLA of any given team. It also allows us to ensure that we are holding up to our SLA.

## Pen Test Your System

When testing our system we found out that:

1. Sanitization of inputs not done
2. Password checks in login was done wrongly

## Test the Security of Your Monitored Team
Found vulnerabilities during penetration testing of http://46.101.119.181:11501/ and http://46.101.119.181:11501/api
- Verbose error messages  
```
WebApplication.Exceptions.UnknownUserException: Unknown user with username: $asd
   at WebApplication.Services.UserService.GetUserFromUsername(String username, CancellationToken ct) in /src/WebApplication/Services/UserService.cs:line 60
   at WebApplication.Controllers.TimelineController.UserTimeline(String username, CancellationToken ct) in /src/WebApplication/Controllers/TimelineController.cs:line 130
   at Microsoft.AspNetCore.Mvc.Infrastructure.ActionMethodExecutor.TaskOfIActionResultExecutor.Execute(IActionResultTypeMapper mapper, ObjectMethodExecutor executor, Object controller, Object[] arguments)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.<InvokeActionMethodAsync>g__Awaited|12_0(ControllerActionInvoker invoker, ValueTask`1 actionResultValueTask)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.<InvokeNextActionFilterAsync>g__Awaited|10_0(ControllerActionInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.Rethrow(ActionExecutedContextSealed context)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.Next(State& next, Scope& scope, Object& state, Boolean& isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker.<InvokeInnerFilterAsync>g__Awaited|13_0(ControllerActionInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeNextResourceFilter>g__Awaited|24_0(ResourceInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.Rethrow(ResourceExecutedContextSealed context)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.Next(State& next, Scope& scope, Object& state, Boolean& isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeFilterPipelineAsync>g__Awaited|19_0(ResourceInvoker invoker, Task lastTask, State next, Scope scope, Object state, Boolean isCompleted)
   at Microsoft.AspNetCore.Mvc.Infrastructure.ResourceInvoker.<InvokeAsync>g__Awaited|17_0(ResourceInvoker invoker, Task task, IDisposable scope)
   at Microsoft.AspNetCore.Routing.EndpointMiddleware.<Invoke>g__AwaitRequestTask|6_0(Endpoint endpoint, Task requestTask, ILogger logger)
   at Microsoft.AspNetCore.Authorization.AuthorizationMiddleware.Invoke(HttpContext context)
   at WebApplication.Startup.<>c.<<Configure>b__3_2>d.MoveNext() in /src/WebApplication/Startup.cs:line 152
--- End of stack trace from previous location where exception was thrown ---
   at Microsoft.AspNetCore.Authentication.AuthenticationMiddleware.Invoke(HttpContext context)
   at Swashbuckle.AspNetCore.SwaggerUI.SwaggerUIMiddleware.Invoke(HttpContext httpContext)
   at Swashbuckle.AspNetCore.Swagger.SwaggerMiddleware.Invoke(HttpContext httpContext, ISwaggerProvider swaggerProvider)
   at Prometheus.HttpMetrics.HttpRequestDurationMiddleware.Invoke(HttpContext context)
   at Prometheus.HttpMetrics.HttpRequestCountMiddleware.Invoke(HttpContext context)
   at Prometheus.HttpMetrics.HttpInProgressMiddleware.Invoke(HttpContext context)
   at Microsoft.AspNetCore.Diagnostics.DeveloperExceptionPageMiddleware.Invoke(HttpContext context)
```
Server errors produce very verbose error messages which may reveal sensitive information about the structure of the application.

- Metrics endpoint exposed

`http://46.101.119.181:11501/metrics`  
The metrics endpoint is exposed to the public, allowing anyone to collect the monitoring information about the app.

- API is not checking the Authorization Header

The API does not check the authorization header, allowing anyone to make requests to the api. This is a problem since we can post messages on behalf of all users without any password: `requests.post("http://46.101.119.181:11501/api/msgs/abc", data=json.dumps({"content": "I don't have the password"}),
 headers=HEADERS)`

- Elastic / Kibana credentials in plaintext

`http://elastic:wpv47zN8@134.209.245.96:9200`  
`http://134.209.245.96:5601/`  
The credentials for Elastisearch are stored in plaintext in the repository, allowing anyone to log into Kibana and look at the system logs.

## Notes
We noticed issues accessing our minitwit site on the 13th of April. At random, we would sometimes get the error `uninitialized constant MiniTwit::App::Error Did you mean? IOError Errno` when making requests. We have been noticing a very high memory usage ever since deploying the ELK stack to our server. We theorize this as potentially being the source of the issue. Our DigitalOcean droplet only has access to 1GB of RAM, which makes this a problem slightly tricky to fix. The ELK stack appears to be consuming a constant 25% of our available memory.
Edit:
This turned out to be a bug in the error logging code that was hiding the actual error. The actual error turned out to be `SQLite3::BusyException: database is locked`. As the API is getting a lot of requests, and the APP isn't, the API has the lock on the database file almost the entire time. This was why we were getting nondeterministic results. In session 10, we are migrating to a managed database, and we hope that this will resolve the issue.


