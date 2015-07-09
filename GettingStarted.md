# Getting Started

The simplest of uses for xpf.Http is to get the contents of a web page or to call a REST API. The following examples show how to achieve that with a few lines of code.

## Retrieve web page content
The following code will retrieve all HTML content from http://www.microsoft.com/. Then add a few additional features necessary to get the final result.

``` csharp
var http = new Http();
var result = await http.Navigate("http://www.microsoft.com")
    .GetAsync<string>();
if(result.StatusCode == HttpStatusCode.OK)
    Console.Write(result.Content);
else
    Console.WriteLine("Status Code: " + result.StatusCode);

```
This example will return the text from the Microsoft site, however this site like many others checks if the requestor is a script or bot. When it detects this it returns a different result. So when this code is run it has contains the following content:

> Your current User-Agent string appears to be from an automated process

To fix this you need to add a user-agent which is achieved easily with the following addition

``` csharp
var http = new Http();
var result = await http.Navigate("http://www.microsoft.com")
    .UserAgent.IE11 // New line
    .GetAsync<string>();
if(result.StatusCode == HttpStatusCode.OK)
    Console.Write(result.Content);
else
    Console.WriteLine("Status Code: " + result.StatusCode);

```
The code will now retrieve the whole HTML page which is 405K! That's a lot of bandwidth, but luckily most web pages including microsoft.com support returning compressed pages if the client requests it. Adding another line of code instructs the server to send a gziped version of the page instead.

``` csharp
var result = await http.Navigate("http://www.microsoft.com")
    .UserAgent.IE11
    .Encoding.Gzip // New line
    .GetAsync<string>();

```
With this small change the data downloaded reduced to only 72K which is more than 5x less, which results in significant bandwidth savings.

## REST API
Another common scenario for xpf.Http is to call REST APIs. In essence there is not much difference as a REST API is just a Http endpoint that returns text. The format of the text however is typically in the form of Json, XML or plain text as in this example.

``` csharp
var http = new Http();
var result = await http.Navigate("http://api.opencnam.com/v2/phone/18776967786")
    .GetAsync<string>();
if (result.StatusCode == HttpStatusCode.OK)
    Console.Write(result.Content);
else
    Console.WriteLine("Status Code: " + result.StatusCode);
``` 
Most line of business applications however will not return plain text but a complex structure typically in Json. The library makes consuming this content straightforward:

``` csharp
var http = new Http();
var result = await http.Navigate("http://api.contoso.com/customer/1234")
    .ResponseContentType.Json // defines the serialization format
    .GetAsync<Customer>();
if (result.StatusCode == HttpStatusCode.OK)
    Console.Write(result.Content.Name);
else
    Console.WriteLine("Status Code: " + result.StatusCode);
        }
``` 
This example calls a REST service that returns a customer record in Json. The library automatically deserializes the content and makes a populated class instance available for use.

These example cover the most commonly used scenarios. There are a number of additional options to cater for more advanced scenarios such as adding security and dealing with form data as well as scraping data from the result. Please refer to the other WiKi pages for more details on these scenarios.

