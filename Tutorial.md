***NOTE that the library currently only supports APIs that return data in JSON format***

## GET
```csharp
var client = new RoasterClient();

var result = await client.GetResultAsync<SomeObjectType>("https://www.myserver.com/someApi.php?");

if (result.Status == Constants.ResultStatus.Success)
{
    //success
    var win = result.Data;
}
else if (result.Status == Constants.ResultStatus.Unauthorized)
{
    //do something
}
else
{
    //do something
}

```

## POST
```csharp
var client = new RoasterClient();

var values = new Dictionary<string, string>
{
    { "something", "someValue" }
};

var result = await client.PostResultAsync<SomeObjectType>("https://www.myserver.com/someApi.php?", values);

if (result.Status == Constants.ResultStatus.Success)
{
    //success
    var win = result.Data;
}
else if (result.Status == Constants.ResultStatus.Unauthorized)
{
    //do something
}
else
{
    //do something
}

```

## Custom error handling
Just make a new class that inherits from the `RoasterClient` and override the `ProcessError<T>` method.
```csharp
public class CustomizedRoasterClient : RoasterClient
{
    protected override async Task<RoasterResult<T>> ProcessError<T>(HttpResponseMessage response, string responseText, Exception ex)
    {
        if (response?.StatusCode == System.Net.HttpStatusCode.BadGateway)
        {
            return new RoasterResult<T>
            {
                Exception = ex,
                Message = "Custom error message 1",
                Status = ResultStatus.Failure
            };
        }

        return new RoasterResult<T>
        {
            Exception = ex,
            Message = "Custom error message 2",
            Status = ResultStatus.Failure
        };
    }
}
```