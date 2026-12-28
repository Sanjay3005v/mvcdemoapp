# mvcdemoapp

An ASP.NET Core MVC demo web application built with .NET 10 (`net10.0`) demonstrating CRUD operations for **Products** and **Customers** using controller-service-model separation and in-memory data storage.

## Tech Stack

- **Framework:** ASP.NET Core MVC (`.NET 10.0` / `Microsoft.NET.Sdk.Web`)
- **Language:** C# (with `Nullable` and `ImplicitUsings` enabled)
- **Views:** Razor (`.cshtml`)
- **Client-Side Libraries (`mvcdemoapp/wwwroot/lib/`):** Bootstrap, jQuery, jQuery Validation, jQuery Validation Unobtrusive

## Project Structure

```text
mvcdemoapp.slnx
└── mvcdemoapp/
    ├── mvcdemoapp.csproj
    ├── Program.cs                        # App configuration, DI registration, default routing
    ├── appsettings.json
    ├── appsettings.Development.json
    ├── Properties/
    │   └── launchSettings.json           # HTTP (5143) and HTTPS (7163) launch profiles
    ├── Controllers/
    │   ├── ProductController.cs          # Product CRUD actions (default route)
    │   ├── CustomerController.cs         # Customer CRUD actions
    │   └── HomeController.cs             # Index, Privacy, and Error actions
    ├── Models/
    │   ├── Product.cs                    # Product model with data annotations
    │   ├── Customer.cs                   # Customer model with data annotations
    │   └── ErrorViewModel.cs
    ├── Services/
    │   ├── IProductService.cs
    │   ├── ProductService.cs             # Singleton in-memory product store (5 seeded items)
    │   ├── ICustomerService.cs
    │   └── CustomerService.cs            # Scoped in-memory customer store (3 seeded items)
    ├── Views/
    │   ├── Product/                      # Index, Details, Create, Edit, Delete
    │   ├── Customer/                     # Index, Details, Create, Edit, Delete
    │   ├── Home/                         # Index, Privacy
    │   └── Shared/                       # _Layout.cshtml, Error.cshtml, validation partial
    └── wwwroot/                          # Static assets (CSS, JS, favicon, lib/)
```

## Features & Endpoints

- **Products (`/Product`, default route `/`)**
  - List all products (`Index`), view details (`Details/{id}`), create (`Create`), edit (`Edit/{id}`), and delete (`Delete/{id}`).
  - Backed by `ProductService` (registered as a singleton in `Program.cs` with 5 pre-seeded products).
- **Customers (`/Customer`)**
  - List all customers (`Index`), view details (`Details/{id}`), create (`Create`), edit (`Edit/{id}`), and delete (`Delete/{id}`).
  - Backed by `CustomerService` (registered as scoped in `Program.cs` with 3 pre-seeded customers).
- **Home (`/Home`)**
  - Standard `Index`, `Privacy`, and `Error` pages.

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download) (matching `<TargetFramework>net10.0</TargetFramework>`)

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Sanjay3005v/mvcdemoapp.git
   cd mvcdemoapp
   ```

2. Build and run the application:
   ```bash
   dotnet run --project mvcdemoapp/mvcdemoapp.csproj
   ```
   Or with the `https` launch profile defined in `mvcdemoapp/Properties/launchSettings.json`:
   ```bash
   dotnet run --project mvcdemoapp/mvcdemoapp.csproj --launch-profile https
   ```

3. Open the app in your browser using the URLs configured in `launchSettings.json`:
   - HTTP: `http://localhost:5143`
   - HTTPS: `https://localhost:7163` (and `http://localhost:5143`)
