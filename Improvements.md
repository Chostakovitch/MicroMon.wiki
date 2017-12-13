Some sides of MicroMon could be improved, concerning design and performances. This section lists some of them and propose solutions.

#### Space complexity

The space complexity of MicroMon is questionable. In particular, MetaResponse are stored forever, although they will never be used after an hour. A "garbage-collector" should be implemented, safely removing old data from the response map. As data is stored in thread-safe structure this shouldn't cause problems.

#### Metric computation performance

There is a major problem in the way metrics are computed. Indeed, the `ComputeMetrics()` method takes a timeframe parameter and extract, for each website, the MetaResponse which timestamp is close enough to the current instant.

So, when each 10 seconds we compute metrics for different timeframes (2 and 10 minutes), or even worse, when each minute we compute metrics for 2, 10 and 60 minutes, the same data is extracted multiple times.

MetaResponse are copied because we do not want to operate on the thread-safe data, because that requires to hold Mutex and prevents new responses to be added. But the point is data is copied multiple times.

For address this, we could copy the data for the last 60 minutes, then pass the start index, the end index and a pointer to the copied data to the `Compute()` method of metrics. The start index reflect when the data begins to fit the timeframe. This would work because slices are ordered, and MetaResponse are added in timestamp order in the response channel. This way, only one copy is needed.

#### Hooks downsides

Hooks allow to analyze computed metrics independently from reporting, which is a good thing. There is actually some problems with this design : 
* Hooks are ugly code. Whether it is the implemented code or the [example of new hook](https://github.com/Chostakovitch/MicroMon/wiki/Proof-of-scalability#adding-a-hook), they have lot of nested loops and heavy type assertions. This is not readable but has to do with `[]WebMetrics` and `Result` implementation, more on that later.
* Currently, hooks are called only with metrics with 2 minutes timeframe. Otherwise, the alerting logic would print records of unavailability multiple time ; in fact once per timeframe. This problem can apply to all other hooks which print information. So currently, hooks cannot treat metrics with 10 minutes timeframe. The solution is to specify in configuration, for each hook, the preferred metric timeframe to call it.
* Hooks returns a string for testing purpose. This is bad design. Hooks should return a generic structure which indicates, for each website, if the hook has been "applied", but this adds a layer of complexity and it is difficult to come up with a general-purpose structure.

#### Embedded structures

Some wrapped structures are difficult to manipulate. For example, hooks and reporters takes a `[]WebMetrics`, which must be thought as a collection of websites which have themselves a collection of `WebMetric`, which are a metric along with its result, each website being associated with a given timeframe for metrics.

This is maybe too nested and not generic. For example, why would reporters operate on `[]WebMetrics` ? The reason is that, within the app, there is always different timeframes for metrics, but it is contextual, not generic.

The solution is to make reporters and hooks operate of a website associated with a timeframe and metrics, essentially a single `WebMetrics`, and let callers handle the case of multiple timeframes.

#### String concatenation

Reporters uses string concatenation, which is poor performance. We could use `bytes.Buffer`, or wait the `strings.Builder` coming with Go 1.10.

#### Abstract types

The generic `Metric` type is great : we can just specify metric names in configuration and manipulate them as a whole. Also, metrics really just aggregate things, so the interface makes sense.

The generic `Result` type is useful because it allows to manipulate computed metrics without knowing the concrete time. Also, the implemented `MetricInt`, `MetricFloat` and composite `MetricMap` allow to describe almost all results. This is ok as long as we just have to **report** them, like reporters do with the `Format()` method.

But when it comes to **analyze** them, like in hooks, this is much harder. We need to find the concrete type of Metric, then find the concrete type of Result, and then cast it. I don't have a solution for making things cleaner.

#### Limited response data

Metrics can only compute data which lies upon MetaResponse structure. So if we want to add a new metric which compute the average response length, we just can't without modifying MetaResponse **and** request logic.

Also, the whole MetaResponse struct is passed to metrics, but they usually need only one of the field.

The only solution I can think about is to pass the a pointer to the `http.Response` to the metrics. But... we need to prevent concurrent reading and response time is computed with `httptrace` capabilities, so we need an extra field to store it. I don't have a satisfying solution. Or we could relax abstraction, and have an individual signature for each metric, which takes only the fields it needs. This solution has major downsides has we cannot manipulate metrics as a whole.

#### Coupling

Exposed methods of `micromon` package can be used individually, which is quite good. But they cannot be seen as modules, as they heavily depends on multiple MicroMon structure. For example, the `Config` struct is used by hooks and by the website watcher.

As some parts of MicroMon are conceptually general-purposed, *i.e.* computing metrics, watching websites, reporting results... they should not depends on contextual types like `Config`.

The solution is to create separates packages for some parts of MicroMon, like the website watcher, which takes standard types arguments. 

#### Lack of tests

No unitary tests are provided. The only "test" is the alerting logic test, which is basically just a simulation which forces to modify hook code to work.

#### Importing or exporting website responses

A lot of requests are performed in order to compute metrics. Each time the application is stopped, the responses are lost. We may propose an option to export them along with the metrics for later usage.

MicroMon could also have an option to import previously exported responses from MicroMon or another tool, which means MicroMon should understand a standard format for web responses.