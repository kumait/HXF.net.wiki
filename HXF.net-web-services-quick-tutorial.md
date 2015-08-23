_This tutorial shows how to create a light-weight web service based on HXF._

***

### Downloading Needed Assemblies



### Creating The Visual Studio Solution

Create a new solution in Visual Studio, the "ASP.NET Empty Web Application" is the recommended template for this tutorial. Set the name of the web project to something like "HXFWebService" and the solution name to "HXFTest".

### Creating Interface and Class
HXF allows you to expose any POCI (Plain Old C# Interface, or to be more accurate any .net interface written in any .net language) as a web service, you are not required to implement any custom interfaces nor using any special attributes, and there is no restriction on the types you can return from your web methods.

Create a new interface and name it as "ISampleService", add two methods to the interface as below.

```c#
public interface ISampleService
{
    string SayHello(string name);
    int Sum(int x, int y);
}
```

Create also a new class that implements the above interface as below.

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

### Creating The Generic Handler

### Testing The Service