# xpf.Http
This library is designed to simplify the tasks associated with accessing http urls. From calling a simple REST API to the more complex multiple-page screen scraping. The library lets you get the job done quickly and intuitively using a fluent API. The following is an example of the most basic of requests to get all the text of a web page:

```csharp
var http = new Http();
var html = await http.Navigate("http://www.microsoft.com/").GetAsync<string>().Content;
```
A slightly more complex example is calling a REST API and automatically deserializing the JSON result into a class instance:

```csharp
var http = new Http();
var customer = await http.Navigate("http://api.mysite.com/getcustomer/1").ResponseContentType.Json.GetAsync<Customer>().Content;
```
The above examples show that it only takes two lines of code to access a REST API or get the content of a web page. However, the library supports many more scenarios which are demonstrated in the WIKI.


