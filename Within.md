To write expressions with timeframes other than the defaults,
write a factory method to supply a `Ticker`.
A good name for such a factory method is `within()`.
Here is a simple implementation:

````
import java.util.concurrent.TimeUnit;

import com.dhemery.polling.SystemClockTicker;
import com.dhemery.polling.Ticker;

public class Within {
    public static Ticker within(long number, TimeUnit unit) {
        return new SystemClockTicker(TimeUnit.MILLISECONDS.convert(number, unit));
    }
}
````

You can then call this factory method in your expressions:

    waitUntil(button, within(10, SECONDS), is(visible()));

### Specifying the Polling Interval

Note that by default `SystemClockTicker` polls every 1000 milliseconds.
If you want a different polling interval,
use the other constructor:

````
public static Ticker within(long number, TimeUnit unit) {
    return new SystemClockTicker(TimeUnit.MILLISECONDS.convert(number, unit), MY_POLLING_INTERVAL));
}
````

### Implement Ticker

If `SystemClockTicker` does not suit your needs,
you may use your own implementation of `Ticker`.