This is an optional [[capability]] that you can add to your [[middleware]] to make it more useful. If you don't choose to implement this interface your [[middleware]] will still provide all of its intended functionality to the application, but it will be harder for the operations team to support your middleware.

The `IAnalysable` interface defines these properties and methods:

| Method or Property | Description |
|--------------------|-------------|
| `IList<IStatisticInformation> AvailableStatistics { get; }` | Returns a list of the values that this [[middleware]] measures about its internal operation |
| `IStatistic GetStatistic(string id);` | Returns a reference to a specific measurement |

The `IStatistic` interface defines these properties and methods:

| Method or Property | Description |
|--------------------|-------------|
| `float Value { get; }` | Returns the current value of this statistic. This is the value that should be displayed, graphed, averaged, trended etc |
| `float Denominator { get; }` | For statistics that represent a ratio of two values, this is the denominator of that ratio. You can multiply the `Denominator` by the `Value` to calculate the numerator of the original ratio. This is useful when combining multiple ratios into an average value. |
| `string Formatted { get; }` | Returns the `Value` property scaled and with units suitable for display to the user |
| `IStatistic Refresh();` | Statistics can use this as a hint that the `Value` property should be updated. Consumers of this interface should assume that the `Value` of the statistic might not change unless they call the `Refresh()` method, but should also assume that the `Value` can change even when `Refresh()` is not called. |

Below is an example useage of this interface:
````
````

Below is an example implementation of this interface:
````
````