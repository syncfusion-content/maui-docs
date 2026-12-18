---
layout: post
title: Technical Indicators in .NET MAUI Cartesian Chart | Syncfusion®
description: Learn how to add and customize technical indicators in the Syncfusion .NET MAUI Cartesian Chart (SfCartesianChart) to analyze market trends and momentum.
platform: maui
control: SfCartesianChart
documentation: ug
keywords: .net maui cartesian chart technical indicators, maui financial chart indicators, sma indicator .net maui, ema indicator .net maui, bollinger bands maui chart, macd indicator maui, rsi indicator maui, stochastic indicator maui, accumulation distribution indicator maui, syncfusion maui charts, sfcartesianchart, financial data analysis.
appliesto: UI Component Suite, Chart SDK
---

# Technical Indicators in .NET MAUI Cartesian Chart (SfCartesianChart)

Technical indicators are statistical tools that analyze financial data, such as open, high, low, and close prices or trading volume, to help identify market trends, momentum, volatility, and potential trading opportunities. In the Syncfusion® .NET MAUI Cartesian Chart, add a technical indicator to the [`TechnicalIndicators`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfCartesianChart.html#Syncfusion_Maui_Charts_SfCartesianChart_TechnicalIndicators) collection.

The following technical indicators are supported:

  * [`AccumulationDistributionIndicator`](#accumulation-distribution-indicator-ad)
  * [`AverageTrueRangeIndicator`](#average-true-range-indicator-atr)
  * [`BollingerBandIndicator`](#bollinger-band-indicator)
  * [`ExponentialAverageIndicator`](#exponential-moving-average-indicator-ema)
  * [`MACDTechnicalIndicator`](#moving-average-convergence-divergence-indicator-macd)
  * [`MomentumTechnicalIndicator`](#momentum-indicator)
  * [`RSITechnicalIndicator`](#relative-strength-index-indicator-rsi)
  * [`SimpleAverageIndicator`](#simple-moving-average-indicator-sma)
  * [`StochasticTechnicalIndicator`](#stochastic-indicator)
  * [`TriangularAverageIndicator`](#triangular-moving-average-indicator-tma)

---

## Adding Technical Indicators to Chart

To render a technical indicator, create an instance of the required indicator and add it to the [`SfCartesianChart.TechnicalIndicators`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.SfCartesianChart.html#Syncfusion_Maui_Charts_SfCartesianChart_TechnicalIndicators) collection.

An indicator can obtain its data in two ways:
1. **Direct Data Binding:** Set [`ItemsSource`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartSeriesBase.html#Syncfusion_Maui_Charts_ChartSeriesBase_ItemsSource) and specify property paths for [`XBindingPath`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.ChartSeriesBase.html#Syncfusion_Maui_Charts_ChartSeriesBase_XBindingPath), [`Open`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_Open), [`High`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_High), [`Low`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_Low), and [`Close`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_Close).
2. **Reusing Series Data:** Set the indicator's [`SeriesName`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_SeriesName) property to match the `Name` of an existing financial series (e.g., [`CandleSeries`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.CandleSeries.html) or [`HiLoOpenCloseSeries`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.HiLoOpenCloseSeries.html)). When `SeriesName` matches an existing series, that series data takes precedence.

### Direct Data Binding

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.XAxes>
        <chart:DateTimeAxis />
    </chart:SfCartesianChart.XAxes>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:SimpleAverageIndicator ItemsSource="{Binding StockData}"
                                      XBindingPath="Date"
                                      Open="Open"
                                      High="High"
                                      Low="Low"
                                      Close="Close"
                                      Period="14" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();
chart.XAxes.Add(new DateTimeAxis());
chart.YAxes.Add(new NumericalAxis());

SimpleAverageIndicator indicator = new SimpleAverageIndicator()
{
    ItemsSource = viewModel.StockData,
    XBindingPath = "Date",
    Open = "Open",
    High = "High",
    Low = "Low",
    Close = "Close",
    Period = 14
};

chart.TechnicalIndicators.Add(indicator);

{% endhighlight %}

{% endtabs %}

### Binding via SeriesName

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart>
    <chart:SfCartesianChart.XAxes>
        <chart:DateTimeAxis />
    </chart:SfCartesianChart.XAxes>
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.Series>
        <chart:CandleSeries Name="PriceSeries"
                            ItemsSource="{Binding StockData}"
                            XBindingPath="Date"
                            Open="Open"
                            High="High"
                            Low="Low"
                            Close="Close" />
    </chart:SfCartesianChart.Series>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:SimpleAverageIndicator SeriesName="PriceSeries" Period="14" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SfCartesianChart chart = new SfCartesianChart();
chart.XAxes.Add(new DateTimeAxis());
chart.YAxes.Add(new NumericalAxis());

CandleSeries series = new CandleSeries()
{
    Name = "PriceSeries",
    ItemsSource = viewModel.StockData,
    XBindingPath = "Date",
    Open = "Open",
    High = "High",
    Low = "Low",
    Close = "Close"
};
chart.Series.Add(series);

chart.TechnicalIndicators.Add(new SimpleAverageIndicator()
{
    SeriesName = "PriceSeries",
    Period = 14
});

{% endhighlight %}

{% endtabs %}

---

## Common Properties and Customization

All technical indicators inherit from [`FinancialTechnicalIndicator`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html) and share the following key properties:

| Property | Description |
|---|---|
| `SeriesName` | Gets or sets the name of the financial series to bind data from, allowing the indicator to calculate values using the series' existing price data. |
| `ItemsSource` | Gets or sets the data collection used to calculate the technical indicator. |
| `XBindingPath` | Gets or sets the property path in the data model for the X-axis values, typically representing dates or time periods. |
| `Open` | Gets or sets the property path in the data model representing the opening price of each data point. |
| `High` | Gets or sets the property path in the data model representing the highest price of each data point. |
| `Low` | Gets or sets the property path in the data model representing the lowest price of each data point. |
| `Close` | Gets or sets the property path in the data model representing the closing price of each data point. |
| `Period` | Gets or sets the number of time periods used to calculate the indicator. The default value is `14`. This property is not applicable to `AccumulationDistributionIndicator`. |
| `Stroke` | Gets or sets the brush used to paint the main line of the technical indicator. The default value is `#2196F3`. |
| `StrokeWidth` | Gets or sets the thickness of the main line of the technical indicator. The default value is `2`. |
| `StrokeDashArray` | Gets or sets a collection of double values that specify the pattern of dashes and gaps used to outline the indicator line. |
| `IsVisible` | Gets or sets a value indicating whether the technical indicator is visible on the chart. The default value is `true`. |
| `Opacity` | Gets or sets the transparency level of the indicator, where `0` is completely transparent and `1` is fully opaque. The default value is `1`. |
| `XAxisName` | Gets or sets the name of the X-axis to associate with the technical indicator. |
| `YAxisName` | Gets or sets the name of the Y-axis to associate with the technical indicator, useful for plotting indicators on a dedicated numerical axis. |
| `Label` | Gets or sets the label text displayed for the indicator in the chart legend. |
| `LegendIcon` | Gets or sets the shape of the icon displayed in the legend for the indicator. The default value is `ChartLegendIconType.HorizontalLine`. |
| `ShowTrackballLabel` | Gets or sets a value indicating whether to display the indicator's value in the chart trackball tooltip. The default value is `true`. |
| `TrackballLabelTemplate` | Gets or sets the custom data template used to format and style the indicator value in the trackball tooltip. |
| `EnableAnimation` | Gets or sets a value indicating whether to animate the indicator line when it is first rendered. The default value is `false`. |

## Associating with Multiple Axes

Oscillators and momentum indicators (such as RSI, MACD, and Stochastic) calculate values on independent scales (e.g., 0 to 100) and should be plotted against a secondary Y-axis using [`YAxisName`](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Charts.FinancialTechnicalIndicator.html#Syncfusion_Maui_Charts_FinancialTechnicalIndicator_YAxisName).

{% tabs %}

{% highlight xaml %}

<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:sys="clr-namespace:System;assembly=mscorlib"
             xmlns:chart="clr-namespace:Syncfusion.Maui.Charts;assembly=Syncfusion.Maui.Charts">
    <chart:SfCartesianChart>
        <chart:SfCartesianChart.YAxes>
            <!-- Primary axis for candlestick prices -->
            <chart:NumericalAxis x:Name="PriceAxis" />
            <!-- Secondary axis on the right for indicator values -->
            <chart:NumericalAxis x:Name="IndicatorAxis"
                                Name="indicatorAxis"
                                CrossesAt="{x:Static Member=sys:Double.MaxValue}"
                                Minimum="0" Maximum="100" Interval="20" />
        </chart:SfCartesianChart.YAxes>

        <chart:SfCartesianChart.Series>
            <chart:CandleSeries Name="OHLC"
                                ItemsSource="{Binding StockData}"
                                XBindingPath="Date"
                                Open="Open" High="High" Low="Low" Close="Close" />
        </chart:SfCartesianChart.Series>

        <chart:SfCartesianChart.TechnicalIndicators>
            <chart:RSITechnicalIndicator SeriesName="OHLC"
                                         YAxisName="indicatorAxis"
                                         Period="14" />
        </chart:SfCartesianChart.TechnicalIndicators>
    </chart:SfCartesianChart>
</ContentPage>

{% endhighlight %}

{% highlight c# %}

RSITechnicalIndicator rsi = new RSITechnicalIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "indicatorAxis",
    Period = 14
};
chart.TechnicalIndicators.Add(rsi);

{% endhighlight %}

{% endtabs %}

---

## Types

The following sections describe each technical indicator, its indicator-specific properties with default values, a code snippet, and a brief usage summary.

### Accumulation Distribution Indicator (A/D)

The **Accumulation Distribution (A/D)** indicator evaluates volume flow relative to price movement, assessing whether money is flowing into (accumulation) or out of (distribution) a security. Use the `Volume` property (default `string.Empty`) to specify the property path in the data model representing trading volume.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="volumeIndicatorAxis" Title="A/D Line" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:AccumulationDistributionIndicator ItemsSource="{Binding StockData}"
                                                 XBindingPath="Date"
                                                 Open="Open"
                                                 High="High"
                                                 Low="Low"
                                                 Close="Close"
                                                 Volume="Volume"
                                                 YAxisName="volumeIndicatorAxis" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

AccumulationDistributionIndicator ad = new AccumulationDistributionIndicator()
{
    ItemsSource = viewModel.StockData,
    XBindingPath = "Date",
    Open = "Open",
    High = "High",
    Low = "Low",
    Close = "Close",
    Volume = "Volume",
    YAxisName = "volumeIndicatorAxis",
};
chart.TechnicalIndicators.Add(ad);

{% endhighlight %}

{% endtabs %}

![Accumulation Distribution Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_ad.png)

A/D requires valid non-negative volume values in the underlying data source. Divergence between the A/D line and market price indicates potential trend weakness or imminent reversal.

---

### Average True Range Indicator (ATR)

The **Average True Range (ATR)** is a volatility indicator created by J. Welles Wilder that measures the degree of market volatility over time using a smoothed moving average of true range values.


{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="atrAxis" Title="ATR" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:AverageTrueRangeIndicator SeriesName="OHLC"
                                         YAxisName="atrAxis" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

AverageTrueRangeIndicator atr = new AverageTrueRangeIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "atrAxis",
};
chart.TechnicalIndicators.Add(atr);

{% endhighlight %}

{% endtabs %}

![Average True Range Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_atr.png)

ATR measures volatility, not price direction: high values imply large price swings, while low values indicate consolidation. It is often used to establish dynamic stop-loss levels and calculate position sizing.

---

### Bollinger Band Indicator

The **Bollinger Band Indicator** measures market volatility by plotting a center moving average line enclosed by upper and lower standard deviation bands. The bands expand during periods of high volatility and contract when volatility is low.

| Property | Description |
|---|---|
| `StandardDeviation` | Gets or sets the multiplier for the standard deviation that determines the band width. The default value is `2`. |
| `UpperStroke` | Gets or sets the brush used to paint the upper band line. The default value is `#C15146`. |
| `UpperStrokeWidth` | Gets or sets the thickness of the upper band line. The default value is `2`. |
| `LowerStroke` | Gets or sets the brush used to paint the lower band line. The default value is `#90A74F`. |
| `LowerStrokeWidth` | Gets or sets the thickness of the lower band line. The default value is `2`. |
| `BandFill` | Gets or sets the brush used to fill the region between the upper and lower bands. The default value is `#1A49454F`. |

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:BollingerBandIndicator SeriesName="OHLC"
                                      Period="14"
                                      StandardDeviation="1"/>
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

BollingerBandIndicator bollinger = new BollingerBandIndicator()
{
    SeriesName = "OHLC",
    Period = 14,
    StandardDeviation = 1,
};
chart.TechnicalIndicators.Add(bollinger);

{% endhighlight %}

{% endtabs %}

![Bollinger Band Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_bollinger_band.png)

Bollinger Bands overlay directly over the price series sharing the primary axis. A "Bollinger Squeeze" (bands narrowing) typically foreshadows a significant volatility expansion.

---

### Exponential Moving Average Indicator (EMA)

The **Exponential Moving Average (EMA)** reduces lag by applying exponentially decreasing weighting factors to older prices, placing higher emphasis on recent data. EMA reacts faster to sudden price shifts than the simple moving average and overlays directly on top of price bars or candles. Use the `ValueType` property (`Open`, `High`, `Low`, or `Close`; default `IndicatorValueType.Close`) to specify which price component is averaged.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:ExponentialAverageIndicator SeriesName="OHLC"
                                           Period="12"
                                           ValueType="Close"
                                           Stroke="#4CAF50"
                                           StrokeWidth="2" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

ExponentialAverageIndicator ema = new ExponentialAverageIndicator()
{
    SeriesName = "OHLC",
    Period = 12,
    ValueType = IndicatorValueType.Close,
    Stroke = new SolidColorBrush(Color.FromArgb("#4CAF50")),
    StrokeWidth = 2
};
chart.TechnicalIndicators.Add(ema);

{% endhighlight %}

{% endtabs %}

![Exponential Moving Average Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_ema.png)

EMA uses the SMA of the first `Period` data points as its baseline initial value before applying recursive weighting. It is preferred by active traders for trend-following strategies that need quick reaction to recent price changes.

---

### Momentum Indicator

The **Momentum Indicator** measures the rate of change of price movements by comparing the current closing price to the closing price `Period` bars ago. It oscillates around a center reference line drawn at `100`, whose appearance can be customized using `UpperStroke` (default `#C15146`) and `UpperStrokeWidth` (default `2`).

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="momentumAxis" Minimum="60" Maximum="140" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:MomentumTechnicalIndicator SeriesName="OHLC"
                                         YAxisName="momentumAxis"/>
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

MomentumTechnicalIndicator momentum = new MomentumTechnicalIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "momentumAxis",
    Period = 14,
};
chart.TechnicalIndicators.Add(momentum);

{% endhighlight %}

{% endtabs %}

![Momentum Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_momentum.png)

Plots values oscillating around 100 on an independent secondary axis. Values above 100 represent accelerating upward momentum; values below 100 indicate downward momentum.

---

### Moving Average Convergence Divergence Indicator (MACD)

The **MACD** is a trend-following momentum oscillator that displays the relationship between two exponential moving averages (short-term and long-term), an exponential signal line, and a divergence histogram. The inherited `Period` property controls the smoothing period for the signal line EMA (default `9`).

| Property | Description |
|---|---|
| `ShortPeriod` | Gets or sets the time period for the faster exponential moving average. The default value is `12`. |
| `LongPeriod` | Gets or sets the time period for the slower exponential moving average. The default value is `26`. |
| `Type` | Gets or sets the render mode of the MACD indicator (`Line`, `Histogram`, or `Both`). The default value is `MACDType.Both`. |
| `MACDLineStroke` | Gets or sets the brush used to paint the MACD line (Fast EMA minus Slow EMA). The default value is `#FCD404`. |
| `MACDLineWidth` | Gets or sets the thickness of the MACD line. The default value is `2`. |
| `PositiveFill` | Gets or sets the fill brush for positive histogram columns above zero. The default value is `#90A74F`. |
| `NegativeFill` | Gets or sets the fill brush for negative histogram columns below zero. The default value is `#C15146`. |

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="macdAxis" Minimum="-10" Maximum="10" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:MACDTechnicalIndicator SeriesName="OHLC"
                                      YAxisName="macdAxis"
                                      Type="Both"
                                      ShortPeriod="12"
                                      LongPeriod="26"
                                      Period="9" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

MACDTechnicalIndicator macd = new MACDTechnicalIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "macdAxis",
    Type = MACDType.Both,
    ShortPeriod = 12,
    LongPeriod = 26,
    Period = 9,
};
chart.TechnicalIndicators.Add(macd);

{% endhighlight %}

{% endtabs %}

![MACD Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_macd.png)

MACD should be bound to a dedicated secondary `NumericalAxis` centered around zero using `YAxisName`. A bullish signal forms when the MACD line crosses above the Signal line; a bearish signal forms when it crosses below.

---

### Relative Strength Index Indicator (RSI)

The **Relative Strength Index (RSI)** is a bounded momentum oscillator that assesses the speed and magnitude of recent price changes on a scale of 0 to 100 to detect overbought and oversold market conditions.

| Property | Description |
|---|---|
| `OverBought` | Gets or sets the threshold value representing the overbought zone. The default value is `80`. |
| `OverSold` | Gets or sets the threshold value representing the oversold zone. The default value is `20`. |
| `ShowZones` | Gets or sets a value indicating whether to draw the horizontal overbought and oversold threshold lines. The default value is `true`. |
| `UpperStroke` | Gets or sets the brush used to paint the overbought threshold line. The default value is `#C15146`. |
| `UpperStrokeWidth` | Gets or sets the thickness of the overbought threshold line. The default value is `2`. |
| `LowerStroke` | Gets or sets the brush used to paint the oversold threshold line. The default value is `#90A74F`. |
| `LowerStrokeWidth` | Gets or sets the thickness of the oversold threshold line. The default value is `2`. |

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="rsiAxis" Minimum="0" Maximum="100" Interval="20" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:RSITechnicalIndicator SeriesName="OHLC"
                                    YAxisName="rsiAxis"
                                    Period="14"
                                    OverBought="70"
                                    OverSold="30"
                                    ShowZones="True" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

RSITechnicalIndicator rsi = new RSITechnicalIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "rsiAxis",
    Period = 14,
    OverBought = 70,
    OverSold = 30,
    ShowZones = true,
};
chart.TechnicalIndicators.Add(rsi);

{% endhighlight %}

{% endtabs %}

![RSI Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_rsi.png)

Set the secondary axis `Minimum` to `0` and `Maximum` to `100`. Values crossing above `70` or `80` suggest an overbought asset; values dropping below `30` or `20` indicate an oversold condition.

---

### Simple Moving Average Indicator (SMA)

The **Simple Moving Average (SMA)** calculates the unweighted arithmetic mean of price values over a defined number of periods to identify trend direction and smooth out short-term price fluctuations. SMA overlays directly over the price series on the primary Y-axis and uses `ValueType` (`Open`, `High`, `Low`, or `Close`; default `IndicatorValueType.Close`) to specify which price component is averaged.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:SimpleAverageIndicator SeriesName="OHLC"
                                      Period="20"
                                      ValueType="Close"/>
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

SimpleAverageIndicator sma = new SimpleAverageIndicator()
{
    SeriesName = "OHLC",
    Period = 20,
    ValueType = IndicatorValueType.Close,
};
chart.TechnicalIndicators.Add(sma);

{% endhighlight %}

{% endtabs %}

![Simple Moving Average Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_sma.png)

Calculation begins after `Period` data points are reached; the indicator does not display points prior to index `Period - 1`. Use SMA for long-term support and resistance analysis where equal weighting across all data points is acceptable.

---

### Stochastic Indicator

The **Stochastic Indicator** is a momentum oscillator comparing a particular closing price of a security to its price range over a specified period. It calculates `%K` (the fast line) and `%D` (the moving average of `%K`), using the inherited `Stroke` and `StrokeWidth` properties to format the `%D` signal line.

| Property | Description |
|---|---|
| `KPeriod` | Gets or sets the smoothing period applied to the `%K` line. The default value is `3`. |
| `DPeriod` | Gets or sets the smoothing period applied to create the `%D` signal line. The default value is `5`. |
| `PeriodLineStroke` | Gets or sets the brush used to paint the `%K` line. The default value is `#F4890B`. |
| `PeriodLineWidth` | Gets or sets the thickness of the `%K` line. The default value is `2`. |
| `UpperStroke` | Gets or sets the brush used to paint the overbought threshold line. The default value is `#C15146`. |
| `UpperStrokeWidth` | Gets or sets the thickness of the overbought threshold line. The default value is `2`. |
| `LowerStroke` | Gets or sets the brush used to paint the oversold threshold line. The default value is `#90A74F`. |
| `LowerStrokeWidth` | Gets or sets the thickness of the oversold threshold line. The default value is `2`. |
| `OverBought` | Gets or sets the threshold value representing the overbought zone. The default value is `80`. |
| `OverSold` | Gets or sets the threshold value representing the oversold zone. The default value is `20`. |
| `ShowZones` | Gets or sets a value indicating whether to display the overbought and oversold threshold lines. The default value is `true`. |

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.YAxes>
        <chart:NumericalAxis x:Name="PriceAxis" />
        <chart:NumericalAxis Name="stochasticAxis" Minimum="0" Maximum="100" Interval="20" />
    </chart:SfCartesianChart.YAxes>

    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:StochasticTechnicalIndicator SeriesName="OHLC"
                                            YAxisName="stochasticAxis"
                                            Period="14"
                                            KPeriod="3"
                                            DPeriod="5"
                                            OverBought="80"
                                            OverSold="20"/>
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

StochasticTechnicalIndicator stochastic = new StochasticTechnicalIndicator()
{
    SeriesName = "OHLC",
    YAxisName = "stochasticAxis",
    Period = 14,
    KPeriod = 3,
    DPeriod = 5,
    OverBought = 80,
    OverSold = 20,
};
chart.TechnicalIndicators.Add(stochastic);

{% endhighlight %}

{% endtabs %}

![Stochastic Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_stochastic.png)

Stochastic values are bounded strictly between 0 and 100. When %K crosses above %D in the oversold territory (below 20), a bullish reversal is indicated.

---

### Triangular Moving Average Indicator (TMA)

The **Triangular Moving Average (TMA)** is a double-smoothed simple moving average (`SMA(SMA(price))`) that assigns the greatest weight to the middle of the price series, creating an ultra-smooth line that filters out high-frequency market noise. Use the `ValueType` property (`Open`, `High`, `Low`, or `Close`; default `IndicatorValueType.Close`) to specify which price component is evaluated.

{% tabs %}

{% highlight xaml %}

<chart:SfCartesianChart xmlns:chart="http://schemas.syncfusion.com/maui">
    <chart:SfCartesianChart.TechnicalIndicators>
        <chart:TriangularAverageIndicator SeriesName="OHLC"
                                          Period="14" />
    </chart:SfCartesianChart.TechnicalIndicators>
</chart:SfCartesianChart>

{% endhighlight %}

{% highlight c# %}

TriangularAverageIndicator tma = new TriangularAverageIndicator()
{
    SeriesName = "OHLC",
    Period = 14,
};
chart.TechnicalIndicators.Add(tma);

{% endhighlight %}

{% endtabs %}

![Triangular Moving Average Indicator in .NET MAUI Cartesian Chart](Technical-Indicators_Images/maui_charts_tma.png)

Because TMA requires two full SMA passes, plotting starts only after `(2 * Period) - 1` data points are available. Due to heavy smoothing, TMA exhibits higher latency than SMA and EMA.

---
