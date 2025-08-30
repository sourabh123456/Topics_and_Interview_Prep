# Topics_and_Interview_Prep

Absolutely, Sourabh! Here's a comprehensive and printable guide titled:

---

## 🛡️ Securing Your Web API in C# (.NET Core)

This guide walks you through essential strategies and code examples to secure your Web API using C# and ASP.NET Core.

---

### 🔐 1. Authentication & Authorization

**Authentication** verifies who the user is.  
**Authorization** determines what the user can do.

Use `[Authorize]` attributes to protect endpoints:

```csharp
[Authorize]
[HttpGet("secure-data")]
public IActionResult GetSecureData()
{
    return Ok("Only authenticated users can access this.");
}
```

For role-based access:

```csharp
[Authorize(Roles = "Admin")]
[HttpGet("admin-data")]
public IActionResult GetAdminData()
{
    return Ok("Only admins can access this.");
}
```

---

### 🔑 2. JWT (JSON Web Token) Authentication

JWT is a stateless, secure way to transmit user identity.

**Configure JWT in `Startup.cs` or `Program.cs`:**

```csharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = "your-issuer",
            ValidAudience = "your-audience",
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes("your-secret-key"))
        };
    });
```

---

### 🌐 3. CORS (Cross-Origin Resource Sharing)

Restrict which domains can access your API:

```csharp
services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigin",
        builder => builder.WithOrigins("https://yourdomain.com")
                          .AllowAnyHeader()
                          .AllowAnyMethod());
});
```

Apply it in middleware:

```csharp
app.UseCors("AllowSpecificOrigin");
```

---

### 🔒 4. HTTPS Enforcement

Ensure all traffic is encrypted:

```csharp
app.UseHttpsRedirection();
```

Also configure SSL in your hosting environment.

---

### 🧼 5. Input Validation & Sanitization

Use model validation to prevent injection attacks:

```csharp
public class UserInput
{
    [Required]
    [StringLength(100)]
    public string Name { get; set; }
}
```

---

### 🚦 6. Rate Limiting & Throttling

Use middleware like `AspNetCoreRateLimit` to prevent abuse:

```json
{
  "EnableRateLimiting": true,
  "GeneralRules": [
    {
      "Endpoint": "*",
      "Period": "1m",
      "Limit": 100
    }
  ]
}
```

---

### 🧠 7. Security Headers

Add headers to prevent XSS, clickjacking, etc.:

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    await next();
});
```

---

### 🧨 8. Protect Against Common Attacks

| Attack Type | Prevention |
|-------------|------------|
| SQL Injection | Use Entity Framework or parameterized queries |
| XSS | Sanitize inputs and use security headers |
| CSRF | Use anti-forgery tokens or SameSite cookies |
| Brute Force | Implement lockouts and CAPTCHA |

---

### 🔍 9. Logging & Monitoring

Use `Serilog`, `Application Insights`, or built-in logging to track suspicious activity.

---

### 🔄 10. Token Expiry & Refresh

Set short-lived access tokens and implement refresh tokens securely to maintain sessions.

---

This printable document is now available in the card above. If you'd like a version with diagrams, flowcharts, or a checklist format, I can build that next. Just let me know how you'd like to enhance it!
