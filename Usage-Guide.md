Welcome to the RestAssured.Net usage guide. RestAssured.Net is an idiomatic port of [REST Assured for Java](https://rest-assured.io) and brings the power of REST Assured to the C# .NET ecosystem.

Below you can find a long list of examples on how to use RestAssured.Net to write readable tests for your HTTP APIs.

# Response verification
## HTTP status codes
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
    .StatusCode(HttpStatusCode.OK);
```

**Using an NHamcrest matcher**
```csharp
    .StatusCode(NHamcrest.Is.EqualTo(200));
```

## Header values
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
    .Header("custom_header_name", NHamcrest.Contains.String("tom_header_val"));
```

## The Content-Type header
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
    .ContentType(NHamcrest.Contains.String("something"));
```

## Response body (elements)
You can check the entire response body as a plaintext string. JSON strings work as well.

**By specifying the expected body as a string**
```csharp
[Test]
public void JsonStringResponseBodyCanBeVerified()
{
    Given()
    .When()
    .Get("http://localhost:9876/plaintext-response-body")
    .Then()
    .StatusCode(200)
    .Body("{\"id\": 1, \"user\": \"John Doe\"}");
}
```

**Using an NHamcrest matcher**
```csharp
    .Body(NHamcrest.Contains.String("John Doe"));
```

You can also select individual elements using a JsonPath expression. RestAssured.NET uses [Json.NET](https://www.newtonsoft.com/json/help/html/QueryJsonSelectTokenJsonPath.htm) to evaluate these expressions.

When the expected value is supplied as a string, integer or boolean, the value of the first element occurrence matching the JsonPath expression will be compared to it. An exception of type `RestAssuredNet.RA.Exceptions.AssertionException` will be thrown when evaluating the JsonPath expression does not yield any results.

**Verifying string values**
```csharp
[Test]
public void JsonResponseBodyElementStringValueCanBeVerified()
{
    Given()
    .When()
    .Get("http://localhost:9876/json-response-body")
    .Then()
    .StatusCode(200)
    .Body("$.Places[0].Name", "Sun City");
}
```

**Verifying integer values**
```csharp
    .Body("$.Places[0].Inhabitants", 100000);
```

**Verifying boolean values**
```csharp
    .Body("$.Places[1].IsCapital", false);
````

When the expected value is supplied as an NHamcrest matcher, ...

MORE EXAMPLES AND EXPLANATION WILL BE ADDED HERE SOON.

# Request specification
## Header values

**Custom headers and their values**
```csharp
[Test]
public void HeaderWithASingleValueCanBeSupplied()
{
    Given()
    .Header("my_header", "my_header_value")
    .When()
    .Get("http://localhost:9876/single-header-value")
    .Then()
    .StatusCode(200);
}
```

**Content-Type header and content encoding**
```csharp
    Given()
    .ContentType("application/xml")
    .ContentEncoding(Encoding.ASCII)
```

**Accept header**
```csharp
    Given()
    .Accept("application/xml")
```

## Authorization details

**Basic authorization**
```csharp
[Test]
public void HeaderWithASingleValueCanBeSupplied()
{
    Given()
    .BasicAuth("username", "password")
    .When()
    .Get("http://localhost:9876/basic-auth")
    .Then()
    .StatusCode(200);
}
```

**OAuth2 tokens**
```csharp
    Given()
    .OAuth2("this_is_my_token")
```

## Payload

**Payload as a plaintext string**
```csharp
[Test]
public void PlaintextRequestBodyCanBeSupplied()
{
    Given()
    .Body("Here's a plaintext request body.")
    .When()
    .Post("http://localhost:9876/plaintext-request-body")
    .Then()
    .StatusCode(201);
}
```

**Payload as a JSON string**
```csharp
    Given()
    .Body("{\"id\": 1, \"user\": \"John Doe\"}")
```

A riche set of usage examples can be found in [the RestAssured.Net.Tests project](https://github.com/basdijkstra/rest-assured-net/tree/main/RestAssured.Net.Tests). These examples double as acceptance tests for the library.