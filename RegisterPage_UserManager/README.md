# Сторінка реєстрації ASP.NET Core Identity (UserManager + роль User)

## Куди покласти файли
Помістіть файли у ваш ASP.NET Core проєкт за шляхом:
- `Areas/Identity/Pages/Account/Register.cshtml` (або `Pages/Account/Register.cshtml`)
- `Areas/Identity/Pages/Account/Register.cshtml.cs` (або `Pages/Account/Register.cshtml.cs`)

*(Якщо у вашому проєкті використовується кастомний `namespace`, додайте його зверху у `Register.cshtml.cs` та оновіть `@model` у `Register.cshtml`.)*

## Що має бути у `Program.cs`
Переконайтеся, що у вас увімкнена підтримка ролей через `.AddRoles<IdentityRole>()`:

```csharp
builder.Services.AddDefaultIdentity<IdentityUser>(options =>
    {
        options.SignIn.RequireConfirmedAccount = false;
    })
    .AddRoles<IdentityRole>()
    .AddEntityFrameworkStores<ApplicationDbContext>();
```
