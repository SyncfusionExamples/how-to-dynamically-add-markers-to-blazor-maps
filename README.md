# Dynamically Add Markers in Syncfusion Blazor Maps

This sample shows how to add markers at runtime to the [Syncfusion Blazor Maps](https://www.syncfusion.com/blazor-components/blazor-map) component in a .NET 10 Blazor Web App.

## Overview

The [map page](Components/Pages/Index.razor) opens with two markers on OpenStreetMap tiles. Select **Add Marker** to append three markers to the bound `ObservableCollection`. The map displays the new markers without reloading the page.

## Features

- Uses Interactive Server rendering and `Syncfusion.Blazor.Maps` 36.1.32.
- Displays OpenStreetMap tiles with zoom enabled.
- Updates markers when the bound collection changes.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Clone or download this repository.
* Open the project (`BlazorMaps.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BlazorMaps.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation:** [Getting started with Blazor Maps in a server app](https://help.syncfusion.com/chart-sdk/blazor/maps/getting-started-with-server-app) and [Maps markers](https://help.syncfusion.com/chart-sdk/blazor/maps/markers).

**Online examples:** [Blazor Maps demos](https://blazor.syncfusion.com/demos/maps/default-functionalities?theme=fluent2).
