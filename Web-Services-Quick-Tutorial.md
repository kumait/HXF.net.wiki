_This tutorial shows how to create a light-weight web service based on HXF._

***

### Downloading Needed Assemblies



### Creating The Visual Studio Solution

Create a new solution in Visual Studio, the "ASP.NET Empty Web Application" is the recommended template for this tutorial. Set the name of the web project to something like "HXFWebService" and the solution name to "HXFTest".

### Creating Interface and Class
HXF allows you to expose any POCI (Plain Old C# Interface, or to be more accurate any .net interface written in any .net language) as a web service, you are not required to implement any custom interfaces nor using any special attributes, and there is no restriction on the types you can return from your web methods.

Create a new interface and name it as `ISampleService`, add two methods to the interface as below.

```c#
public interface ISampleService
{
    string SayHello(string name);
    int Sum(int x, int y);
}
```

Create also a new class named `SampleService` that implements the above interface as below.

```c#
public class SampleService: ISampleService
{
    public string SayHello(string name)
    {
        return "Hello, " + name;
    }

    public int Sum(int x, int y)
    {
        return x + y;
    }
}
```

That's all you need from your side. It is time now to expose the above interface as a HXF web service.

### Creating The Generic Handler

Add a Generic Handler to your project and name it as "Service.ashx" for example, the code for the new handler will look like below.

```c#
public class Service : IHttpHandler
{

    public void ProcessRequest(HttpContext context)
    {
        context.Response.ContentType = "text/plain";
        context.Response.Write("Hello World");
    }

    public bool IsReusable
    {
        get
        {
            return false;
        }
    }
}
```

The core of HXF-WS depends on a the `HxfHandler` class which implements `IHttpHandler`. So, You are going to change your handler code to make it extend `HxfHandler` instead of implementing `IHttpHandler` directly. You will also write a constructor in your handler to tell the HXF what interfaces are you going to expose as services. Note that you can use a single handler to expose multiple interfaces as one service.

Change your handler code to look as below.

```c#
public class Service : HxfHandler
{
    public Service()
    {
        ServiceConfig sconf = new ServiceConfig("sample", "Sample HXF Service");
        sconf.AddInterfaceConfig("test", "test service", typeof(ISampleService), typeof(SampleService));
        this.runtimeConfig.ServiceConfig = sconf;
    }
}
```

The above code shows how simple it is to expose an interface as a web service, as you can see, you need only to create a `ServiceConfig` instance and add the interfaces you need to be exposed to it, the last line assigns your `ServiceConfig` instance to the `runtimeConfig` property of `HxfHandler`. You can use `runtimeConfig` to customize the handler such as enabling [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) or adding a latency to your service. This is covered in other tutorials. 

### Testing The Service

It is now the time to check if your service is running correctly. To do this, run your web project and navigate to your generic handler, Visual Studio doesn't allow a handler to be set as a start up page so you might need to enter the URL for the handler manually in your browser. The image below shows what you should see when you navigate to the handler URL.

HXF-WS depends on a simple JSON-based language to describe the web service, the service descriptor serves as a standard way to describe the service. Click on "View Service Description" link to see the service description of your service, you should see something like this:

```json
{
  "Name": "sample",
  "Platform": "DOTNET",
  "Description": "Sample HXF Service",
  "Url": null,
  "Interfaces": [
    {
      "Name": "test",
      "Description": "test service",
      "Methods": [
        {
          "Name": "SayHello",
          "Description": null,
          "Parameters": [
            {
              "Name": "name",
              "Description": null,
              "Type": "String"
            }
          ],
          "ReturnType": "String"
        },
        {
          "Name": "Sum",
          "Description": null,
          "Parameters": [
            {
              "Name": "x",
              "Description": null,
              "Type": "Int32"
            },
            {
              "Name": "y",
              "Description": null,
              "Type": "Int32"
            }
          ],
          "ReturnType": "Int32"
        }
      ]
    }
  ]
}
```

The next section will show you how to consume the service you created.
