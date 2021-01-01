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

