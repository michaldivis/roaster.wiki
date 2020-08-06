# How to use tutorial

```csharp
using Roaster;
using Roaster.Models;

var client = RoasterClient.Create(TimeSpan.FromSeconds(10));

var values = new Dictionary<string, string>
{
    { "hash", "testHash"},
};

var result = await client.GetPostResultAsync<SomeObjectType>("https://www.myserver.com/api.php?", values );

if (result.Status == Constants.ResultStatus.Success)
{
    //success
    var win = result.Result;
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

