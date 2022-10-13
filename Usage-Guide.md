Welcome to the RestAssured.Net usage guide. RestAssured.Net is an idiomatic port of [REST Assured for Java](https://rest-assured.io) and brings the power of REST Assured to the C# .NET ecosystem.

# Contents

## Checking response status codes
Checking the HTTP status code of your responses can be done in several ways.

### By specifying the expected status code as as integer
```csharp
[Test]
public void StatusCodeIndicatingSuccessCanBeVerifiedAsInteger()
{
    Given()
    .When()
    .Get("http://localhost:9876/http-status-code-ok")
    .Then()
    .StatusCode(200);
}
```

### By specifying the expected status code as an `HttpStatusCode` value
```csharp
[Test]
public void StatusCodeIndicatingSuccessCanBeVerifiedAsHttpStatusCode()
{
    Given()
    .When()
    .Get("http://localhost:9876/http-status-code-ok")
    .Then()
    .StatusCode(HttpStatusCode.OK);
}
```

### Using an NHamcrest matcher
```csharp
[Test]
public void StatusCodeIndicatingSuccessCanBeVerifiedUsingNHamcrestEqualToMatcher()
{
    Given()
    .When()
    .Get("http://localhost:9876/http-status-code-ok")
    .Then()
    .StatusCode(NHamcrest.Is.EqualTo(200));
}
```