---
layout: post
title: Appearance in .NET MAUI Sunburst Chart | Syncfusion®
description: Appearance in .NET MAUI Sunburst Chart allows customization of chart visuals using colors, palettes and styling options.
platform: maui
control: SfSunburstChart
documentation: ug
appliesto: UI Component Suite, Chart SDK
---

# Appearance in .NET MAUI Sunburst Chart

The appearance of the [SfSunburstChart](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html) can be customized using properties such as Title, Angle, Radius, Inner radius, and Stroke, which allow you to enhance the visual presentation of your application.

N> **Prerequisite:** Ensure that the required NuGet package is installed, the necessary namespaces are imported, and the **Sunburst Chart** control is properly configured in your application. For detailed setup and configuration instructions, refer to the **[Getting Started](https://help.syncfusion.com/maui/sunburstchart/getting-started)** guide.

## Add a Title
The title of the sunburst chart provides quick information to the user about the data being plotted in the chart. The [Title](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_Title) property accepts a `View` and is used to set a title for the sunburst chart. The following example uses a `Label` as the title within a `ContentPage`.

{% tabs %} 

{% highlight xaml %}

<sunburst:SfSunburstChart>
    <sunburst:SfSunburstChart.Title>
        <Label Text="Employees Count"/>
    </sunburst:SfSunburstChart.Title>
    <!-- code omitted for brevity -->
</sunburst:SfSunburstChart>

{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();
sunburst.Title = new Label()
{
    Text = "Employees Count"
};

// code omitted for brevity
this.Content = sunburst;

{% endhighlight %}

{% endtabs %}  


## Angle

The start angle and end angle of the sunburst chart can be adjusted by using the [StartAngle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_StartAngle) and [EndAngle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_EndAngle) properties. The default values are `StartAngle = 0` and `EndAngle = 360`. Angles are measured clockwise starting from the right-middle edge of the chart (the 3 o'clock position), which is defined as `0°`.

{% tabs %} 

{% highlight xaml %}

<sunburst:SfSunburstChart ItemsSource="{Binding DataSource}" 
                          StartAngle="180"
                          EndAngle="360"
                          ValueMemberPath="EmployeesCount">
    <!-- code omitted for brevity -->
</sunburst:SfSunburstChart>
 
{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();
sunburst.ItemsSource = (new SunburstViewModel()).DataSource;
sunburst.StartAngle = 180;
sunburst.EndAngle = 360;
sunburst.ValueMemberPath = "EmployeesCount";
// code omitted for brevity
this.Content = sunburst;

{% endhighlight %}

{% endtabs %}

![Angle customization in MAUI Sunburst Chart.](Appearance_images/maui_angle_customization.png)

## Radius

The sunburst chart allows you to customize the radius by using the [Radius](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_Radius) property. The default value of this property is `0.9`, and the value ranges from `0` to `1`. To maintain a valid chart layout, the `Radius` value should be greater than the `InnerRadius` value.

{% tabs %} 

{% highlight xaml %}

<sunburst:SfSunburstChart ItemsSource="{Binding DataSource}"
                          Radius="0.7"
                          ValueMemberPath="EmployeesCount">
    <!-- code omitted for brevity -->
</sunburst:SfSunburstChart>
 
{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();
sunburst.ItemsSource = (new SunburstViewModel()).DataSource;
sunburst.Radius = 0.7;
sunburst.ValueMemberPath = "EmployeesCount";
// code omitted for brevity
this.Content = sunburst;

{% endhighlight %}

{% endtabs %}

![Radius in MAUI Sunburst Chart.](Appearance_images/maui_radius_output.png)

## Inner radius

The sunburst chart allows you to customize the inner radius by using the [InnerRadius](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_InnerRadius) property. The default value of this property is `0.25`, and the value ranges from `0` to `1`. Ensure the `InnerRadius` value is less than the `Radius` value; otherwise, the chart layout may not render as expected.

{% tabs %} 

{% highlight xaml %}

<sunburst:SfSunburstChart ItemsSource="{Binding DataSource}"
                          InnerRadius="0.4"
                          ValueMemberPath="EmployeesCount">
    <!-- code omitted for brevity -->
</sunburst:SfSunburstChart>
 
{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();
sunburst.ItemsSource = (new SunburstViewModel()).DataSource;
sunburst.InnerRadius = 0.4;
sunburst.ValueMemberPath = "EmployeesCount";
// code omitted for brevity
this.Content = sunburst;

{% endhighlight %}

{% endtabs %}

![Inner radius in MAUI Sunburst Chart.](Appearance_images/maui_inner_radius_output.png)

## Stroke

Stroke color and stroke width of the sunburst chart can be customized by using the [Stroke](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_Stroke) and [StrokeWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SfSunburstChart.html#Syncfusion_Maui_SunburstChart_SfSunburstChart_StrokeWidth) properties respectively. The Stroke is applied to all segments across all levels of the chart. The default value of `StrokeWidth` is `1`, and the default `Stroke` is `White`.

{% tabs %} 

{% highlight xaml %}

<sunburst:SfSunburstChart ItemsSource="{Binding DataSource}" 
                          Stroke="Black"
                          StrokeWidth="2"
                          ValueMemberPath="EmployeesCount">
    <!-- code omitted for brevity -->
</sunburst:SfSunburstChart>
 
{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();
sunburst.ItemsSource = (new SunburstViewModel()).DataSource;
sunburst.Stroke = Colors.Black;
sunburst.StrokeWidth = 2;
sunburst.ValueMemberPath = "EmployeesCount";
// code omitted for brevity
this.Content = sunburst;

{% endhighlight %}

{% endtabs %}

![Stroke and stroke width in MAUI Sunburst Chart.](Appearance_images/maui_stroke_output.png)

## Level Based Segment Coloring

The appearance of segments at each hierarchy level can be customized by using the [Fill](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SunburstHierarchicalLevel.html#Syncfusion_Maui_SunburstChart_SunburstHierarchicalLevel_Fill) property of the [SunburstHierarchicalLevel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SunburstHierarchicalLevel.html). This property applies the specified brush to all segments generated from the corresponding hierarchy level, allowing each level to have a distinct visual appearance and making it easier to identify the hierarchy depth.

N> When the [Fill](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.SunburstChart.SunburstHierarchicalLevel.html#Syncfusion_Maui_SunburstChart_SunburstHierarchicalLevel_Fill) property is set to `null`, the Sunburst Chart uses the existing palette based color assignment behavior.

{% tabs %}

{% highlight xaml %}

<sunburst:SfSunburstChart>
    <!-- code omitted for brevity -->
    <sunburst:SfSunburstChart.Levels>
        <sunburst:SunburstHierarchicalLevel GroupMemberPath="Country" Fill="#8E0F97"/>
        <sunburst:SunburstHierarchicalLevel GroupMemberPath="Department" Fill="#008F00"/>
        <sunburst:SunburstHierarchicalLevel GroupMemberPath="JobGroup" Fill="#1313FF"/>
        <sunburst:SunburstHierarchicalLevel GroupMemberPath="Designation" Fill="#F9A602" />
    </sunburst:SfSunburstChart.Levels>
</sunburst:SfSunburstChart>

{% endhighlight %}

{% highlight c# %}

SfSunburstChart sunburst = new SfSunburstChart();

sunburst.Levels.Add(new SunburstHierarchicalLevel()
{
    GroupMemberPath = "Country",
    Fill = Color.FromArgb("#8E0F97")
});
sunburst.Levels.Add(new SunburstHierarchicalLevel()
{
    GroupMemberPath = "Department",
    Fill = Color.FromArgb("#008F00")
});
sunburst.Levels.Add(new SunburstHierarchicalLevel()
{
    GroupMemberPath = "JobGroup",
    Fill = Color.FromArgb("#1313FF")
});
sunburst.Levels.Add(new SunburstHierarchicalLevel()
{
    GroupMemberPath = "Designation",
    Fill = Color.FromArgb("#F9A602")
});

// code omitted for brevity

this.Content = sunburst;

{% endhighlight %}

{% endtabs %}

![Level based segment coloring in .NET MAUI Sunburst Chart](Appearance_images/maui_level_based_segment_coloring.png)
