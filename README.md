# Gestion Facture - Repair Invoices and Mission Orders

A Windows desktop application for managing a vehicle fleet's paperwork: repair invoices from garages and mission orders (Ordres de Mission, ODM). Records are stored in a local SQLite database and can be searched, edited, deleted and exported to Excel. The interface is in French.

## Features

- Home screen with shortcuts to mission orders, repair invoices, new entries and vehicle settings
- Vehicles: add vehicles that are then selectable in invoices and mission orders
- Repair invoices: invoice number, invoice date, garage, vehicle, amount, voucher number (N° bon), payment date and mileage
- Mission orders: ODM number, date, destination, vehicle, mileage, beneficiary, position (qualité) and amount
- Edit and delete existing invoices and mission orders
- Search invoices by invoice number, vehicle or voucher number, and mission orders by ODM number or vehicle, optionally within a date range
- Total amount of the listed records
- Export of the listed records to Excel (Microsoft Office Interop), including a total row
- Toast-style alert messages for validation and confirmations
- Visual Studio Setup project to build an installer

## Tech Stack

- C# / Windows Forms, .NET Framework 4.6
- SQLite (System.Data.SQLite.Core 1.0.112)
- Microsoft.Office.Interop.Excel for exports
- Microsoft ReportViewer, Microsoft.SqlServer.Types
- Visual Studio Installer Project (`Setup1`)

## Project Structure

```
simpleDatabase6.sln
simpleDatabase7/
  Program.cs              Entry point and SQLite connection
  acceulle.cs             Home screen
  Facture.cs              New repair invoice
  Editfacture.cs          Edit an invoice
  Showallfacture.cs       Invoice list, search, total and Excel export
  odm.cs                  New mission order
  Editodm.cs              Edit a mission order
  Showallodm.cs           Mission order list, search, total and Excel export
  vehicules.cs            Vehicle management
  Form_Alert.cs           Notification popup
  DGVPrinter.cs           DataGridView printing helper
Setup1/                   Installer project
```

## Database

The application opens the SQLite file `base_Donnée_ODM.db3` in the current user's Documents folder. It expects these tables:

- `vehicules` (`id`, `vehicule`)
- `facture` (`N°facture`, `DateFacture`, `GARAGE`, `VEHICULE`, `MONTANT`, `N°BON`, `DatePaiement`, `KILOMÉTRAGE`)
- `ODM` (`n°ODM`, `DATE`, `DESTINATION`, `VEHICULE`, `KILOMÉTRAGE`, `BÉNÉFICIANT`, `MONTANT`, `QUALITÉ`)

The `VEHICULE` column of `facture` and `ODM` references `vehicules.id`.

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.6
- Microsoft Excel (for the Excel export)
- Microsoft Visual Studio Installer Projects extension (only to build `Setup1`)

### Run

1. Create the SQLite database `base_Donnée_ODM.db3` with the tables above and place it in your Documents folder.
2. Open `simpleDatabase6.sln` in Visual Studio and restore the NuGet packages.
3. Build and run the `simpleDatabase7` project.

## Usage

- Start by adding your vehicles from the settings screen.
- Use "nouvelle facture" and "nouvelle ODM" to record repair invoices and mission orders.
- Open the lists to search, edit or delete records, see the total amount and export the results to Excel.
