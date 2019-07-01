# Synopsis

ReChart is a full-fledged charting- and trading (ReTrade will use ReChart as it's base) software written in Red (Red/System for performance-critical parts). The goal is to have the following features implemented:

Charting:
- multiple chart-types like Candle-Sticks, Renko, Bars, Scatter, Pie, Point&Figure, Kagi, Range, ...
- multiple draw-styles like candles, hollow candles, lines, bars, stars, dots, ...

Trading:
- volume analysis tools like market-profile, number-bars, VSA and order-flow
- various indicators like SMA, Ichimoku, ATR,...
- indicators on indicators (data in → indicator → data out; stack-able)
- strategies (bots)
- various data-feeds like Bardata, Cryptocurrencies, Forex, iQFeed, Quandl, TT, CQG,...

Both:
- plugins to extend everything from chart-types to draw-styles to feeds
- console-mode and GUI mode
- integrated update and sharing features

# Mandatory Chart types
ReChart should at least offer the standard chart-tyes found in software-packages like Office:
https://support.office.com/en-us/article/Available-chart-types-in-Office-a6187218-807e-4103-9e0a-27cdb19afb90

## Elements of a Chart
There are a few significant frameworks/libs which should be taken as an inspiration and ideas but also serve as a blueprint for the specific chart types. The supported chart-types of bot frameworks/libs are feature-complete and offer a wide array of various customizations.
- https://matplotlib.org
- https://www.tug.org/PSTricks/main.cgi/
- http://www.texample.net/tikz/examples/
- https://oss.oetiker.ch/rrdtool/
- http://www.gnuplot.info/

TiKZ, PGF, and PSTricks offer much more than charts, but for this project, only the charting functionalities are being considered.

RRDTool is unique because it's a round-robin database for storing and visualizing a specific amount of data which is set at creation time.

![Taken from https://matplotlib.org/](https://matplotlib.org/_images/anatomy.png)

The image was taken from https://matplotlib.org/_images/anatomy.png.

A chart has many elements which we need to implement. Refer to the picture above:
- ticks (major and minor)
- tick labels (major and minor)
- axis
- axis labels
- lines
- grid
- legend
- spines
- axes

Charts can either be static or dynamic/interactive. The differences are:
- animations
- showing tool-tips when hovered over the chart elements
- zooming into the chart (e.g., a candlestick chart; if zoomed into a candle it would show a new chart using a finer-grained aggregation)
- 2D and 3D plots

Every single element should be user-definable:
- fonts (color, size)
- length, color, line type and width of ticks, axis, spines, grids, and legend
- ticks need to be shown based on the size of the tick-label, so the labels are not colliding
- legend placement (corners, middle, free-form)
- arrowheads
- cartesian and polar coordinates

Multiple charts can share the same canvas (axes), which can be achieved by using sections as described below.

Implementation of the tools needs to be distinguishing between charting and trading. Charts offer axes and represent the data as a whole.
Trading would be an application using single or multiple charts combined with other widgets like input fields, text-areas, tex-grids, indicator and element management, trade entry, position management, trade analysis and more.

# Implemented/PoC Chart types/elements
- pie/donut
- bar/column
- line
- scatter
- scales
- animation/tweeing as a PoC

# Architecture

ReChart's main element is a Canvas, which everything can be drawn on and is implemented as a **face!**. The canvas is separated into regions, which hold their data and drawing-elements.
The following example explains the idea:

Canvas: holds the scales (horizontal and vertical scales) and all other regions

→ region 1 holds the chart-data like Point&Figure

→ region 2 holds an indicator like ATR

→ region 3 holds a volume indicator

A new region is added below the latest region but they can switch positions. Each indicator can be added to a region. The logic of adding a new indicator is the following:

→ adding an indicator to an existing region will add it as an overlay to the existing region
→ adding an indicator to a new region will add the region with its indicator below the latest region

> what do you mean by "below"?
>> Imagine the complete canvas is region 1 with a basic chart on it. When adding a new indicator/chart that should not be layered on top of the existing one, the existing chart-region will be scaled in the y-axis and the new region with the second indicator-chart will be drawn below. Like splitting an editor window vertically.
>> I see, but why vertically? What if I want to split it horizontally? And how to add new layer?

→ indicators can use other indicator's data as input

## Plugin-System

Every element should be implemented as a plug-in (chart-types, chart-styles, scales, indicators...). This enables combining chart-styles with chart-types without the need to re-implement a different chart-style for every chart-type.
E.g. Point&Figure can be plotted with various styles: candle, bar, X and O, stars, dots,...

### API

The API is kept simple but very flexible by utilizing parse.

The following shows the API interface and it's usage with an example of the chart-style "dot".

> does that mean that there will be multiple separate styles, not global `chart` style with options?
>> Yes. The global chart-styles will just be implemented as a plugin as well instead of implementing them in the code-base. Any chart-style can be applied to any chart-type. E.g. a candle-stick chart, bar chart etc. can use boxes, hollow-boxes, stars, dots as the "candle"
>> Ok, that makes sense, I guess.

Each plugin defines a context named after the plug-in:

    dot: context [

Each plug-in implements the function "plot". It takes only one input-parameter "data", which contains every information needed for the plug-in.

    plot: func [
        data [block!]
        /local
            rule [block!]
            block [block!]
        return: [block!]
    ]

The body of the plot function will implement the parsing rule and draw-block creation.

    block: copy []
    
    rule: [
        set value           [integer! | float!]
        set position        pair!
        set width           integer!
        set border-color    [lit-word! | word! | tuple!]
        set body-color      [lit-word! | word! | tuple!]
    ]

The rule defined in the plug-in parses the data.

Pros:

- the plugin knows which data it needs and how to handle it
- the plugin will not crash on invalid data passed to it
- the plugin will not draw anything on invalid data passed to it

Cons:

- the caller needs to know what data the plugin needs
- the data cannot be passed with explicit types

    if parse data rule [
        block: compose ['fill-pen (body-color) 'pen (border-color) 'circle as-pair position/x position/y - value width * 0.5]
    ]
    
    reduce block

The plug-in would create and return a draw-block if the data were valid. It will return an empty block on invalid data.

## Scales

Scales are a special element as they manipulate how data is presented to the user. They can scale, pan and zoom the visual representation of the data on the canvas.

Therefore there are two design considerations.

### Scales implemented as a face!

Scales will be implemented as a **face!** as the parent ****of the canvas.
This approach has the following pros and cons

Pros:

- event handling of the scales is separated
- no hit-box testing
- scales manipulate the chart not the other way round

Cons:

- may have a performance impact because of the use of multiple faces
- Charts are drawn in a face! hierarchy

> Cons: this limits charts look. I don’t think it’s worth it, separate event handling is not that much work. Imagine `tab-panel` would be split into two faces - tabs and tab-area. It doesn’t make much sense, styles should be self-contained.
>> How will it limit chart looks? The scales can be placed anywhere and their look is specified through its plugin. I agree event-handling is not that much work it's just a decision what element has driven the others (the scale driving the canvas or the other way round; zooming and panning can be achieved through the scales as well). I agree that styles should be self-contained but is the scale a part of the style? I think of the scale as the driver of the chart.
>>> If you want to place scales anywhere, for example on top of chart, then you need to use some negative offsets with manual placement and you're losing the advantage of automatic placing by VID system. If scales are the driver of the chart than you can argue that tab buttons are the driver of tab style and should be separate face. 

### Scales implemented as a drawing block of the chart

Scales will be implemented as a drawing-block and is an element of the canvas.
This approach has the following pros and cons

Pros:

- may have better performance because of the lack of a face hierarchy
- it's just a draw-block as all other elements

Cons:

- event handling is done by the canvas and logic needs to be implemented for the scales
- hit-box testing is required
- canvas manipulated data not the other way round

> see above
>> Noted.

## Aggregators

Incoming time-series data needs to be aggregated depending on the chart type. There are two categories of aggregation/chart-types:

1. time-dependent
2. time-independent

Time-dependent aggregation aggregates the incoming data based on a given period. The period is based on time. E.g. 1 minute, 20 minutes, 5 days, etc.

Time-independent aggregation aggregates the incoming data based on a given period as well, but the period can be everything different from time. E.g. ticks, volume, trades, etc.

Whenever the data-aggregation equals the period, a new chart-element will be drawn. Different chart-types have different aggregation logic, which will be implemented in a plug-in.

> There should be also third type (or variation of first type) - value-dependent aggregation: when certain number of values is reached, update the chart.
>> Yes, both chart-types can be seen as a value-dependent aggregation: Time-dependent charts depend on the time value and the time-independent charts on a different value. They are just called time-independent because they depend on a different value then time.
>>> Ok.

## Data-feeds and data-format

Time-series data is simple in construction, highly compressible and fast but needs a high-quality data-feed. I, therefore, suggest the use of the [DTC](https://www.dtcprotocol.org/) protocol for the data-feed and [TeaFiles](http://discretelogics.com/teafiles/) for the data format. Both are stable, high-performance and free solutions crafted especially for time-series data.

### Structure of a time-series data in memory:

Each data point consists of Timestamp, Open, High, Low, Close, Volume (TOHLCV). Every single component is stored in an array of a fixed size. The array is a FIFO queue.
By using an array for each component, only the data needed can be passed to an indicator/strategy. A flag of the aggregator function will also specify which array will be available/data stored, so the application will only store and use the data it needs.

> This is very trade-chart centric. There’s a lot of charts that don’t need 5 values per data point, two or one is enough usually. This rule should be more relaxed to support non-trading data.
>> I agree on that and that's why I decided to split the data into independent arrays. If the chart only needs 2 values per data-point there will only be 2 arrays used. The aggregator will create the necessary arrays. Let me rephrase it: Each data-point uses the data needed which is stored separately in corresponding arrays.
>>> I see, that makes sense.