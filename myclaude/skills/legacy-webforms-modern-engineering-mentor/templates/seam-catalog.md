# Seam Catalog for Web Forms

## Static dependency seam

Before:

```csharp
var value = ConfigurationManager.AppSettings["SomeKey"];
```

Possible seam:

```csharp
public interface IAppSettings
{
    string Get(string key);
}
```

## Clock seam

Before:

```csharp
var now = DateTime.Now;
```

Possible seam:

```csharp
public interface IClock
{
    DateTime Now { get; }
}
```

## Email seam

Before:

```csharp
EmailHelper.Send(to, subject, body);
```

Possible seam:

```csharp
public interface IEmailSender
{
    void Send(string to, string subject, string body);
}
```

## Database seam

Before:

```csharp
var dal = new CustomerDal();
dal.Save(customer);
```

Possible seam:

```csharp
public interface ICustomerRepository
{
    void Save(Customer customer);
}
```

## Web Forms event handler seam

Before extracting:

```csharp
protected void Submit_Click(object sender, EventArgs e)
{
    // validation
    // database
    // email
    // redirect
}
```

First extraction:

```csharp
protected void Submit_Click(object sender, EventArgs e)
{
    var request = BuildSubmitRequestFromPage();
    var result = _submitService.Submit(request);
    ApplySubmitResultToPage(result);
}
```

Test the service decision logic first.
