# RestAssured.Net Usage Guide

Welcome to the RestAssured.Net usage guide. RestAssured.NET is an idiomatic port of the [Java REST Assured library](https://rest-assured.io) and brings the power of REST Assured to the C# .NET ecosystem.

Using RestAssured.Net, writing a test for an HTTP-based API is as simple as

```csharp
[Test]
public void JsonResponseBodyElementStringValueCanBeVerified()
{
    Given()
    .When()
    .Get("http://api.zippopotam.us/us/90210")
    .Then()
    .StatusCode(200)
    .And()
    .Body("$.places[0].state", NHamcrest.Is.EqualTo("California"));
}
```