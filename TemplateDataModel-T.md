## TemplateDataModel<T> - Baseclass for TemplateDataModels 

The 'TemplateDataModel<T>' acts as a baseclass of TemplateDataModels for RazorTemplateEngine

> Note: If you use the 'RazorTemplateEngine' ensure that your modelclass inherits from TemplateDataModel

**TemplateDataModel<T>**
```csharp
    public class TemplateDataModel<T>
    {
        [JsonIgnore]
        public new T Model { get; set; }
    }
```
---

## Example implementation of a Model 

*Person.cs*
```csharp
namespace MbSoftLab.TemplateEngine.Core.Demo
{
    public class Person : TemplateDataModel<Person>
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public List<string> Tags { get; set; }
        public Address Address { get; set; }
        public List<Order> Orders { get; set; }
    }
}
```

*Person.cshtml*
```html
@inherits MbSoftLab.TemplateEngine.Core.Demo.Person
<h1>Hello @Model.FirstName</h1> 
```
