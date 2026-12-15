# Blazor Shop

رابط کاربری مدیریت فروشگاه با **Blazor Web App در .NET 10** که به API پروژه [Architecture](https://github.com/rouzbehtondkar/Architecture) متصل می‌شود.

## امکانات

- مشاهده فهرست محصولات و موجودی
- ثبت محصول جدید
- ویرایش نام، توضیحات و قیمت
- حذف محصول
- افزایش و کاهش موجودی از مسیرهای مستقل Inventory
- نمایش خلاصه تعداد محصولات، مجموع موجودی و ارزش تقریبی موجودی

## پیش‌نیازها

- .NET 10 SDK
- اجرای API پروژه Architecture و اتصال موفق آن به SQL Server

## اجرای پروژه

ابتدا API بک‌اند را در ترمینالی جداگانه اجرا کنید:

```bash
cd Architecture
git switch feature/product-inventory-management
dotnet restore
dotnet run --project src/ShopArchitecture.Presentation --urls http://localhost:5000
```

سپس این مخزن را دریافت و اجرا کنید:

```bash
git clone https://github.com/rouzbehtondkar/blazor.git
cd blazor/BlazorShop
dotnet restore
dotnet run
```

آدرس محلی Blazor در خروجی دستور `dotnet run` نمایش داده می‌شود. آن را در مرورگر باز کنید.

## آدرس API

آدرس پیش‌فرض بک‌اند در فایل `appsettings.json` تنظیم شده است:

```json
{
  "ApiSettings": {
    "BaseUrl": "http://localhost:5000"
  }
}
```

اگر API روی آدرس دیگری اجرا شد، مقدار `BaseUrl` را تغییر دهید.

## نکته اتصال

در این نسخه از **Interactive Server** استفاده شده است؛ بنابراین درخواست‌های HTTP از سمت سرور Blazor به API ارسال می‌شوند و برای این ارتباط نیازی به تنظیم CORS در API نداریم.

## ساختار

```text
BlazorShop
├── Components
│   ├── Layout
│   │   └── MainLayout.razor
│   ├── Pages
│   │   └── Home.razor
│   ├── App.razor
│   ├── Routes.razor
│   └── _Imports.razor
├── wwwroot
│   └── app.css
├── appsettings.json
├── Program.cs
└── BlazorShop.csproj
```
