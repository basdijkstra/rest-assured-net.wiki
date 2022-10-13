Welcome to the RestAssured.Net usage guide. RestAssured.Net is an idiomatic port of [REST Assured for Java](https://rest-assured.io) and brings the power of REST Assured to the C# .NET ecosystem.

Below you can find a long list of examples on how to use RestAssured.Net to write readable tests for your HTTP APIs.

# Checking response status codes
Checking the HTTP status code of your responses can be done in several ways.

**By specifying the expected status code as as integer**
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

**By specifying the expected status code as an `HttpStatusCode` value**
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

**Using an NHamcrest matcher**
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

# Checking response header values
**By specifying the expected header value as a string**
```csharp
[Test]
public void MultipleResponseHeadersCanBeVerified()
{
    Given()
    .When()
    .Get("http://localhost:9876/custom-multiple-response-headers")
    .Then()
    .StatusCode(200)
    .And() // Example of using the And() syntactic sugar method in response verification.
    .Header("custom_header_name", "custom_header_value")
    .And()
    .Header("another_header", "another_value");
}
```

**Using an NHamcrest matcher**
```csharp
[Test]
public void SingleResponseHeaderCanBeVerifiedUsingNHamcrestMatcher()
{
    Given()
    .When()
    .Get("http://localhost:9876/custom-response-header")
    .Then()
    .StatusCode(200)
    .Header("custom_header_name", NHamcrest.Contains.String("tom_header_val"));
}
```

# Checking response Content-Type header
**By specifying the expected value as a string**
```csharp
[Test]
public void ResponseContentTypeHeaderCanBeVerified()
{
    Given()
    .When()
    .Get("http://localhost:9876/custom-response-content-type-header")
    .Then()
    .StatusCode(200)
    .ContentType("application/something");
}
```

**Using an NHamcrest matcher**
```csharp
[Test]
public void ResponseContentTypeHeaderCanBeVerifiedUsingNHamcrestMatcher()
{
    Given()
    .When()
    .Get("http://localhost:9876/custom-response-content-type-header")
    .Then()
    .StatusCode(200)
    .ContentType(NHamcrest.Contains.String("something"));
}
```