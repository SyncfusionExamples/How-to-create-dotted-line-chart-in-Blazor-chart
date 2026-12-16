# How-to-create-dotted-line-chart-in-Blazor-chart 

This article explains how to create dotted line in [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) Component.

**Creating dotted line chart in Blazor chart**:

A line chart in Blazor displays information as a series of data points connected by straight-line segments. [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) provides support to create a dotted line chart using built-in APIs. Dotted and dashed lines can be rendered using the [DashArray](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeries.html#Syncfusion_Blazor_Charts_ChartSeries_DashArray) property in [ChartSeries](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeries.html). This property defines the pattern of dashes and gaps used to stroke lines in line type series. 

## Features

- **Dotted line visualization** - Demonstrates how to create dotted line series in a Blazor Chart using custom dash patterns.
- **Custom line styling** - Configures line appearance with customizable stroke styles, including dotted and dashed lines.
- **Enhanced data differentiation** - Distinguishes chart series visually through unique line patterns for better analysis.
- **Improved data presentation** - Makes charts more informative by highlighting specific trends, forecasts, or reference data with dotted lines.
- **Series appearance customization** - Allows developers to control line styles, colors, widths, and rendering behavior.
- **Trend visualization** - Provides an effective way to represent projected values, target metrics, or secondary data series.
- **Interactive Chart experience** - Combines customized line styles with chart features such as tooltips, legends, and data labels.
- **Flexible Chart configuration** - Demonstrates how to apply visual customizations without altering the underlying data source.
- **Syncfusion Chart integration** - Showcases line series styling capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DottedLine.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DottedLine.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Olympic Medals">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>
	
    <ChartSeriesCollection>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="Y" Width="3" Opacity="0.5"
                     DashArray="5,5" Fill="blue" Type="ChartSeriesType.Line">
        </ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code{

    public class ChartData
    {
        public string X { get; set; }
        public double Y { get; set; }
    }
	
    public List<ChartData> MedalDetails = new List<ChartData>
	{
        new ChartData { X= "South Korea", Y= 39.4 },
        new ChartData { X= "India", Y= 61.3 },
        new ChartData { X= "Pakistan", Y= 20.4 },
        new ChartData { X= "Germany", Y= 65.1 },
        new ChartData { X= "Australia", Y= 15.8 },
        new ChartData { X= "Italy", Y= 29.2 },
        new ChartData { X= "United Kingdom", Y= 44.6 },
        new ChartData { X= "Saudi Arabia", Y= 9.7 },
        new ChartData { X= "Russia", Y= 40.8 },
        new ChartData { X= "Mexico", Y= 31 },
        new ChartData { X= "Brazil", Y= 75.9 },
        new ChartData { X= "China", Y= 51.4 }
    };
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![Dotted line in Blazor chart](/dotted-line.png)
 
## References

* **Documentation**: https://help.syncfusion.com/chart-sdk/blazor/charts/chart-types/line

* **Online example**: https://blazor.syncfusion.com/demos/chart/dashed-line?theme=fluent2