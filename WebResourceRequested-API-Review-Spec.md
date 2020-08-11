<!-- The purpose of this spec is to describe a new feature and
its APIs that make up a new feature in WinUI. -->

<!-- There are two audiences for the spec. The first are people
that want to evaluate and give feedback on the API, as part of
the submission process.  When it's complete
it will be incorporated into the public documentation at
docs.microsoft.com (http://docs.microsoft.com/uwp/toolkits/winui/).
Hopefully we'll be able to copy it mostly verbatim.
So the second audience is everyone that reads there to learn how
and why to use this API. -->

# Background
<!-- Use this section to provide background context for the new API(s) 
in this spec. -->

<!-- This section and the appendix are the only sections that likely
do not get copied to docs.microsoft.com; they're just an aid to reading this spec. -->

<!-- If you're modifying an existing API, included a link here to the
existing page(s) -->

<!-- For example, this section is a place to explain why you're adding this API rather than
modifying an existing API. -->

<!-- For example, this is a place to provide a brief explanation of some dependent
area, just explanation enough to understand this new API, rather than telling
the reader "go read 100 pages of background information posted at ...". -->
In response to a high volume of user feedback and bug reports, the WebView2 team re-investigated the implementation of the [Web Resource Requested](https://docs.microsoft.com/en-us/microsoft-edge/webview2/reference/dotnet/0-9-538/microsoft-web-webview2-core-corewebview2#webresourcerequested) event for WebView2 on .NET. The investigation showed that the .NET types: `HttpRequestMessage` and `HttpResponseMessage` don’t have parity with COM’s `WebResourceRequested` and `WebResource Response` interfaces, specifically for non-http URIs. Therefore, instead of converting COM types to the existing .NET `HTTPRequestMessage` and `HttpResponseMessage` types, the COM types will be exposed directly. 

In this document we describe the updated API. We'd appreciate your feedback.


# Description
<!-- Use this section to provide a brief description of the feature.
For an example, see the introduction to the PasswordBox control 
(http://docs.microsoft.com/windows/uwp/design/controls-and-patterns/password-box). -->

The `WebResourceRequested` event fires when the WebView is performing an HTTP request to a matching URL and resource context filter that was added with `AddWebResourceRequestedFilter`. 

We have modified `CoreWebView2HttpRequest`, `CoreWebView2HttpResponse` API and its corresponding `CoreWebView2HttpRequestHeaders`, `CoreWebView2HttpResponseHeaders` and `CoreWebView2HttpHeadersCollectionIterator` behaviors.

# Examples
<!-- Use this section to explain the features of the API, showing
example code with each description. The general format is: 
  feature explanation,
  example code
  feature explanation,
  example code
  etc.-->
  
<!-- Code samples should be in C# and/or C++/WinRT -->

<!-- As an example of this section, see the Examples section for the PasswordBox control 
(https://docs.microsoft.com/windows/uwp/design/controls-and-patterns/password-box#examples). --> 


The following code snippet demonstrates how to use the updated WebResourceRequested API:

```c#
// Note: The COM types WebResourceRequested are exposed rather than HttpRequestMessage
this.webView2Control.CoreWebView2.WebResourceRequested += CoreWebView2_WebResourceRequested;
this.webView2Control.CoreWebView2.AddWebResourceRequestedFilter("*", CoreWebView2WebResourceContext.Image);

// Note: You must create a custom environment to create custom WebResourceResponse
private async void CreateEnvironment()
{
    var environment = await CoreWebView2Environment.CreateAsync();
    await this.webView2Control.EnsureCoreWebView2Async(environment);
    Environment = environment;
    this.webView2Control.Source = new Uri("https://www.bing.com/");
}

private void CoreWebView2_WebResourceRequested(object sender, CoreWebView2WebResourceRequestedEventArgs e)
{
    // Set and access the header
    DateTimeOffset value = DateTimeOffset.UtcNow;
    e.Request.Headers.SetHeader("Date", value.ToString());
    var addedDate = e.Request.Headers.GetHeader("Date");
            
    // e.Request.Headers is enumerable
    foreach(var current in e.Request.Headers)
    Console.WriteLine(current);

    // Create response object for custom response and set it
    CoreWebView2WebResourceResponse response = Environment.CreateWebResourceResponse(null, 403, "Blocked", "");
    e.Response = response;

    // statusCode will now be accessible and equal to 403
    var code = e.Response.StatusCode;
}
```

# Remarks
<!-- Explanation and guidance that doesn't fit into the Examples section. -->

<!-- APIs should only throw exceptions in exceptional conditions; basically,
only when there's a bug in the caller, such as argument exception.  But if for some
reason it's necessary for a caller to catch an exception from an API, call that
out with an explanation either here or in the Examples -->

Because the COM API does not have Reset support, based on [IEnumerator.Reset Method](https://docs.microsoft.com/dotnet/api/system.collections.ienumerator.reset?view=netcore-3.1#System_Collections_IEnumerator_Reset), `NotSupportedException()` will be thrown.

# API Notes
<!-- Option 1: Give a one or two line description of each API (type
and member), or at least the ones that aren't obvious
from their name.  These descriptions are what show up
in IntelliSense. For properties, specify the default value of the property if it
isn't the type's default (for example an int-typed property that doesn't default to zero.) -->

<!-- Option 2: Put these descriptions in the below API Details section,
with a "///" comment above the member or type. -->
Below is a more detailed list of the changes to the API surface:

```C#
// Return type of EventArgs.Request and EventArgs.Response changed from existing .NET types to custom types
WebResourceRequestedEventArgs.Request: HttpRequestMessage => CoreWebView2WebResourceRequest
WebResourceRequestedEventArgs.Response: HttpResponseMessage => CoreWebView2WebResourceResponse
CoreWebView2NavigationStartingEventArgs.RequestHeaders: HttpRequestHeaders => CoreWebView2HttpRequestHeaders

// Corresponding Request properties changed from existing HttpRequestMessage properites to custom properties
HttpRequestMessage.RequestUri => CoreWebView2WebResourceRequest.Uri
HttpRequestMessage.Method => CoreWebView2WebResourceRequest.Method
HttpRequestMessage.Content => CoreWebView2WebResourceRequest.Content
HttpRequestMessage.Headers => CoreWebView2WebResourceRequest.Headers  (return type HttpRequestHeaders => CoreWebView2HttpRequestHeaders)

// Corresponding Response properties changed from existing HttpResponseMessage properites to custom properties
HttpResponseMessage.Content => CoreWebView2WebResourceResponse.Content
HttpResponseMessage.Headers => CoreWebView2WebResourceResponse.Headers (return type HttpResponseHeaders => CoreWebView2HttpResponseHeaders)
HttpResponseMessage.StatusCode => CoreWebView2WebResourceResponse.StatusCode
HttpResponseMessage.ReasonPhrase => CoreWebView2WebResourceResponse.ReasonPhrase

// Corresponding Request Header properties changed from HttpRequestHeaders properties to custom properties 
HttpRequestHeaders.GetValues => CoreWebView2HttpRequestHeaders.GetHeader
HttpRequestHeaders.Contains => CoreWebView2HttpRequestHeaders.Contains
HttpRequestHeaders.Add => CoreWebView2HttpRequestHeaders.SetHeader
HttpRequestHeaders.Remove => CoreWebView2HttpRequestHeaders.RemoveHeader
HttpRequestHeaders.GetEnumerator => CoreWebView2HttpRequestHeaders.GetEnumerator (return type HttpHeaders => CoreWebView2HttpHeadersCollectionIterator)

// Corresponding Response Header properties changed from HttpResponseHeaders properties to custom properties 
HttpResponseHeaders.Add => CoreWebView2HttpResponseHeaders.AppendHeader
HttpResponseHeaders.Contains => CoreWebView2HttpResponseHeaders.Contains
HttpResponseHeaders.GetValues => CoreWebView2HttpResponseHeaders.GetHeader
HttpResponseHeaders.GetEnumerator => CoreWebView2HttpResponseHeaders.GetEnumerator (return type HttpHeaders => CoreWebView2HttpHeadersCollectionIterator)
```

# API Details
<!-- The exact API, in MIDL3 format (https://docs.microsoft.com/en-us/uwp/midl-3/) -->

```c#
namespace Microsoft.Web.WebView2.Core
{
    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2WebResourceRequest
    {
        public string Uri { get; set; };
        public string Method { get; set; };
        public Stream Content { get; set; };
        public CoreWebView2HttpRequestHeaders Headers { get; };
    }

    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2WebResourceResponse
    {
        public Stream Content { get; set; };
        public CoreWebView2HttpResponseHeaders Headers { get; };
        public int StatusCode { get; set; };
        public string ReasonPhrase { get; set; };
    }

    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2Environment
    {
        public CoreWebView2WebResourceResponse CreateWebResourceResponse(Stream Content, int StatusCode, string ReasonPhrase, string Headers);
    }
    
    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2HttpResponseHeaders
    {
        public void AppendHeader(string name, string value);
        public bool Contains(string name);
        public string GetHeader(string name);
        public CoreWebView2HttpHeadersCollectionIterator GetHeaders(string name);
        public CoreWebView2HttpHeadersCollectionIterator GetIterator();
    }

    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2HttpRequestHeaders
    {
        public void SetHeader(string name, string value);
        public void RemoveHeader(string name);
        public bool Contains(string name);
        public string GetHeader(string name);
        public CoreWebView2HttpHeadersCollectionIterator GetHeaders(string name);
        public CoreWebView2HttpHeadersCollectionIterator GetIterator();
    }

    // Generated from COM, Please refer to COM documentation for details
    public partial class CoreWebView2HttpHeadersCollectionIterator
    {
        public bool HasCurrentHeader;
        public bool MoveNext();
        private void GetCurrentHeader(out string name, out string value); // Note: developer should instead call Current to get the current header
    }

    public partial class CoreWebView2HttpRequestHeaders : IEnumerable
    {
        CoreWebView2HttpHeadersCollectionIterator GetEnumerator();
    }

    public partial class CoreWebView2HttpResponseHeaders : IEnumerable
    {
        CoreWebView2HttpHeadersCollectionIterator GetEnumerator();
    }

    public partial class CoreWebView2HttpHeadersCollectionIterator : IEnumerator
    {
        void Reset();
        KeyValuePair<string, string> Current;
    }
}
```

