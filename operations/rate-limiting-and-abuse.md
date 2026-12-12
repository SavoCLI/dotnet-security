# Rate limiting and abuse resistance

Load when: rate limiting, brute force, credential stuffing, enumeration, throttling, lockout, slow loris, quota.

## Rule

Every unauthenticated or expensive endpoint gets a budget. Rate limiting
is capacity protection and abuse shaping: it slows password guessing,
scraping, and resource exhaustion to speeds where detection and
economics favour the defender.

## ASP.NET Core mechanics

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("login", httpContext =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: $"{httpContext.Connection.RemoteIpAddress}:{httpContext.Request.Form["username"]}",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 5,
                Window = TimeSpan.FromMinutes(1),
            }));
});
app.UseRateLimiter();
```

- Choose partitions that match the abuse: per-IP for generic floods,
  per-account-plus-IP for credential attacks (per-IP alone fails behind
  NATs and botnets; per-account alone enables lockout DoS against a
  victim, so combine with alerting and recovery paths).
- Windows (fixed/sliding), token buckets (bursty-but-bounded), and
  concurrency limiters (cap in-flight expensive work) are different
  shapes; pick per endpoint class, not one global number.
- Return `429` with `Retry-After` from the limiter; generated clients
  and browsers handle it sanely, custom error bodies break retry logic.

## Abuse-specific notes

- **Login/OTP/reset flows**: strict limits, breached-password screening
  (see `../authentication/passwords-and-hashing.md`), and enumeration-safe
  responses ("if an account exists..." with identical timing/shape
  where feasible).
- **Lockout is a denial-of-service lever**: account lockout after N
  failures lets attackers freeze victims. Prefer progressive delays,
  CAPTCHA/step-up after thresholds, and monitored alerts over hard
  permanent lockouts.
- **Expensive endpoints** (exports, reports, search): concurrency caps
  and per-user quotas, queue rejection with `503`+`Retry-After` rather
  than unbounded queueing.
- **Slow clients**: request header/body timeouts at the server
  (Kestrel limits) complement limiter policies; limiters count requests,
  timeouts bound their cost.

## Boundaries

Rate limiting is not authentication and not a substitute for fixing
O(n) query endpoints. Limits set from guesses get tuned from metrics:
publish limiter rejection rates per policy so thresholds are operated,
not vibes.

## Check before merging

- Auth, reset, OTP, search/export endpoints have named policies.
- Partitions reflect the abuse shape; `429` + `Retry-After` verified.
- Lockout design cannot be weaponised against innocent accounts.
- Rejection metrics are visible and alerted.
