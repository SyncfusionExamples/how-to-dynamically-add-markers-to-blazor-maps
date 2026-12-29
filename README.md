# Dynamically Add Markers in Syncfusion Blazor Maps

This sample shows how to add markers at runtime to the [Syncfusion Blazor Maps](https://www.syncfusion.com/blazor-components/blazor-map) component in a .NET 10 Blazor Web App.

## Overview

The [map page](Components/Pages/Index.razor) opens with two markers on OpenStreetMap tiles. Select **Add Marker** to append three markers to the bound `ObservableCollection`. The map displays the new markers without reloading the page.

## Features

- Uses Interactive Server rendering and `Syncfusion.Blazor.Maps` 36.1.32.
- Displays OpenStreetMap tiles with zoom enabled.
- Updates markers when the bound collection changes.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). No .NET MAUI workload is required.
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/).
- Network access to OpenStreetMap for the map tiles.
- A [Syncfusion license](https://www.syncfusion.com/sales/pricing?category=ui-components) for the installed package version. Set `SYNCFUSION_LICENSE_KEY` in the environment without committing the key.

## Run with Visual Studio

**Visual Studio 2026:** Open [BlazorMaps.csproj](BlazorMaps.csproj) and launch it with the project launch profile.

**Visual Studio Code:** Open the project folder and launch the Blazor Web App with C# Dev Kit.

## References

**Documentation:** [Getting started with Blazor Maps in a server app](https://help.syncfusion.com/chart-sdk/blazor/maps/getting-started-with-server-app) and [Maps markers](https://help.syncfusion.com/chart-sdk/blazor/maps/markers).

**Online examples:** [Blazor Maps demos](https://blazor.syncfusion.com/demos/maps/default-functionalities?theme=fluent2).
