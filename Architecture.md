## Overview

MicroMon is a single package which exposes general-purpose types and methods to monitor websites. They are slightly coupled but abstract enough to allow further additions/features without modifying the whole code structure.

* [Configuration](#configuration)
* [Watching](#watching-websites)
* [Storage](#storing-responses)
* [Metrics](#computing-and-storing-metrics)
* [Reporting](#report-computed-metrics)
* [Hooks](#doing-extra-work-on-metrics)

## Configuration

The `Config` type mirrors the YAML configuration file structure. There is not much to say about it but a lot of methods relies on it.

## Watching websites

The `MetaResponse` stores information about a website HTTP response, such as response time, HTTP code, etc. The method `WatchWebsites()` allows to automate requesting of websites by launching separate goroutines for each one, and putting the `MetaResponse` in a common channel.

For maximum accuracy, the response time is computed ignoring DNS Lookup and TLS handshake, thanks to `httptrace` capabilities (it is precisely defined as the duration between the end of connection establishment and the first response byte received).

## Storing responses

`respMap` and `safeData` types are provided through constructors as a thread-safe way to store `MetaResponse`. Indeed, there is a high chance (like in the proposed logic) that the structure which stores response is accessed concurrently, *e.g.* one writer who fetch the channel and multiple readers who compute metrics over different timeframes.

`safeData` provides a `Mutex` and `respMap` is just an alias for `map[string]*safeData`.

## Computing and storing metrics

The interface `Metric` defines what a metric should do ; well, just aggregate `MetaResponse` into a single result. Each struct implementing a `Compute([]MetaResponse) Result` method behaves like a `Metric` ; in addition it must have a `Description()` and a `Name()` method to describe what the metric does.

To handle the multiple possible results (floats, integers, strings, maps...), the interface `Result` defines what a computed metric should look like. Each struct implementing a `Format(bool) string` is a valid `Result`. For example, `MetricInt` represents an integer result ; `MetricMap` is a composite result which can hold any type of other `Result`.

The types `WebMetric` and `WebMetrics` are wrappers ; respectively the association of a `Metric` and its `Result`, and a mapping between a website's name, a set of `WebMetric` and a corresponding timeframe. This helps to pack information.

## Report computed metrics

One metrics have been computed and stored in packed structure (`WebMetrics`), they are ready to be **reported**, *i.e.* formatted and written.

The type `Reporter` does that with the exposed method `Report([]WebMetrics)`. This is kind of *batch reporting*, *i.e.* reporting multiple metrics for multiple websites and multiple timeframes in one call.

`Reporter` have a `Formatter` field and a `*log.Logger` field to be as generic as possible. `Formatter` is an interface which describes what a formatter should do : 

* Format a single metric and its result ;
* Format a bunch of metrics ;
* Provide a surrounding prefix/suffix.

To illustrate the flexibility of `Formatter`, two are implemented : a `DefaultFormatter`, which formats metric in logging style, and a `XMLFormatter`, allowing ulterior parsing and processing.

The `Logger` field allows to write in any `io.Writer` : this could be `stdout`, this could be a file. 

## Doing extra work on metrics

All the components presented above allow to watch websites, compute metrics and report them generically. This is flexible for changing reporting or adding new metrics, but *not* for adding extra work on computed metrics (doing it in `Reporter` would be poor design).

**Hooks** are designed for this purpose. Hooks are meant to be called every time a new set of metrics are computed, **without causing any side-effects** over reporting or results. Examples of hooks are : 

* Implementing an alerting logic, which warns the user when a website is down and keeps trace of recovery events (this is actually done) ;
* Sending metrics by calling an API ;
* Logging meta-metrics, such as maximum response time of all websites since the beginning ;
* Issuing warning when HTTP response code suddenly changes (this is actually shown [here](https://github.com/Chostakovitch/MicroMon/wiki/Proof-of-scalability#adding-a-hook)

These examples do not belong to reporting. As most of them require keeping trace of previous metrics, and as it is not the responsibility of the caller (which just sends a new bunch of metrics), hooks are **closures**.

The interface `Hooker` just contains a method which returns a `Hook`, closed by a configuration (`Config`). This allows to configure hooks behavior in the YAML file.

As an example, `AlertHook` return a hook which check when a website availability is behind a threshold defined in configuration, and store information about the failure. It is capable to mark it as recovered when the website has recovered, and print history of unavailability/recoveries every time it is called.