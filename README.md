# IntraDotNet.AspNetCore.Wasm

WebAssembly polyfill for enabling Windows features when targeting an intranet environment.

## Features

- Browser console logging (`ILogger` provider that writes to the browser console)
- HTTP request handling with browser credentials (`BrowserIncludeRequestCredentialsDelegatingHandler`)

## Supported frameworks

- `net10.0`
- `net11.0`

## Installation

Install the package using the `dotnet` CLI:

```sh
dotnet add package IntraDotNet.AspNetCore.Wasm
```

## Usage

The package is intended for Blazor WebAssembly apps. Register the features in `Program.cs` using `WebAssemblyHostBuilder`.

### Browser Console Logging

Add browser console logging to your Blazor WebAssembly application with the `AddBrowserConsole` extension method:

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.Logging;
using IntraDotNet.AspNetCore.Wasm.BrowserConsole;

var builder = WebAssemblyHostBuilder.CreateDefault(args);

builder.Logging.AddBrowserConsole();

await builder.Build().RunAsync();
```

#### Configuration

The logger reads its minimum log level from `Logging:LogLevel:Default` in `wwwroot/appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

### HTTP Request Handling with Browser Credentials

`BrowserIncludeRequestCredentialsDelegatingHandler` sets `BrowserRequestCredentials.Include` on outgoing requests, so the browser sends credentials (such as cookies) with the request.

Add the `Microsoft.Extensions.Http` package if your app does not already reference it:

```sh
dotnet add package Microsoft.Extensions.Http
```

Register the handler with `IHttpClientFactory` in `Program.cs`:

```csharp
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Microsoft.Extensions.DependencyInjection;
using IntraDotNet.AspNetCore.Wasm.Fetch;

var builder = WebAssemblyHostBuilder.CreateDefault(args);

builder.Services.AddHttpClient("MyClient")
    .ConfigurePrimaryHttpMessageHandler<BrowserIncludeRequestCredentialsDelegatingHandler>();

await builder.Build().RunAsync();
```

Then inject `IHttpClientFactory` and create the named client where needed:

```razor
@using System.Net.Http
@inject IHttpClientFactory HttpClientFactory

@code {
    protected override async Task OnInitializedAsync()
    {
        var client = HttpClientFactory.CreateClient("MyClient");
        var response = await client.GetAsync("https://localhost:5001/api/WeatherForecast");
        var data = await response.Content.ReadAsStringAsync();
    }
}
```

You can also pass the handler directly to an `HttpClient`:

```csharp
using IntraDotNet.AspNetCore.Wasm.Fetch;

var client = new HttpClient(new BrowserIncludeRequestCredentialsDelegatingHandler());
```

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the release process and NuGet Trusted Publishing setup.

## License

This project is licensed under the MIT License.
