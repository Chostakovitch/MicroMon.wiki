## Overview

MicroMon can be used in two ways : 

1. With a provided command to launch the complete monitoring logic.
2. By using the exposed methods of the package as a library (which is not the original purpose).

This page shows how to use both ways.

## Launching MicroMon

The package `main` provides a command to start MicroMon : 

`usage: micromon [-c path] [-test]`

The optional `-c` flag uses `path` as a configuration file. Default is relative `mm.conf`. The optional `-test` flag ignores `-c` and runs tests specified by the app (currently, test for the alerting logic).

## Configuring MicroMon

MicroMon can be configured with a **YAML** file. A complete example is given below : 

```yaml
websites:
  github:
    url: https://github.com/
    interval: 5
  datadog:
    url: https://www.datadoghq.com/

metrics:
  - averageTime
  - maxTime
  - codeCount
  - availability

hooks:
  - alert

format: xml
report: out.log

defaultinterval: 10
timeout: 3
availthreshold: 80
```

The example is almost self-explained. All field names but **must be lowercase**. 

* `websites` : name and URL are mandatory, interval is optional **if** the `defaultInterval` field is set. You can add as many websites as you want.
* `metrics` : names of the metrics you wish to compute for the set of websites. Can be empty. Only those of this example are currently implemented.
* `hooks` : name of the hooks to execute on computed metrics. For more explanations see [hooks](https://github.com/Chostakovitch/MicroMon/wiki/Architecture#doing-extra-work-on-metrics). The only hook currently implemented is `alert`, which provide unavailability and recovery detection and reporting.
* `format` and `report` : optional fields. If not specified, the metrics are formatted in log fashion and reported in console. This example shows how to use an XML formatter and write metrics to a file named `out.log`.
* `defaultinterval` : optional integer field **only if** all websites have a proper check interval. It is a default fallback.
* `timeout` : **mandatory** integer field which defines a timeout for websites responses. If the timeout is reached, website is considered to be unavailable at the time (this does not stop measuring).
* `availthreshold` : a integer dirty field (which should belong to alert hook) to specify the threshold behind which a website is considered to be unavailable (in the last two minutes). Here it is 80%.

## Using as a library

Although MicroMon is essentially an application, some parts can be reused to implement other logic. Especially, the [Start()](https://github.com/Chostakovitch/MicroMon/blob/master/app.go#L9) method just arranges calls to build the logic. Below are some examples of using MicroMon as a library.

#### Visiting website

This example shows how to visit a website and get some information on the response.

```go
//Timeout is 3 seconds
resp, _ := micromon.CheckUrl("https://github.com", 3*time.Second)
fmt.Printf("%v", resp)
```

This prints `{https://github.com  200 {13728219470936917917 465572428 0x8c39e0} 155.07725ms 2017-12-13 16:15:10.756389968 +0100 CET m=+0.621404369 true}`. We can see the response code, the timestamp, the response time, the availability...

#### Collect responses

This example shows how to collect responses from a website in a thread-safe structure without computing any metric.

```go
//Websites to watch and check intervals
webs := map[string]Website{"github": Website{"https://github.com", 3}}

//Get response channel
ch := WatchWebsites(Config{Websites: webs})

//Gather incoming response
data := NewSafeData()
for {
	resp := <-ch
	fmt.Printf("%v\n", resp)
	data.Mux.Lock()
	data.Datas = append(data.Datas, resp)
	data.Mux.Unlock()
}
```
You will get the following in console : 

```
{https://github.com github 200 {13728219954923450288 3514393843 0x932ba0} 239.133451ms 2017-12-13 16:22:41.569477796 +0100 CET m=+3.754344562 true}
{https://github.com github 200 {13728219957989413081 6359131513 0x932ba0} 154.101608ms 2017-12-13 16:22:44.329135642 +0100 CET m=+6.514002339 true}
{https://github.com github 200 {13728219961187075107 9335568067 0x932ba0} 153.883079ms 2017-12-13 16:22:47.30514282 +0100 CET m=+9.490009447 true}
{https://github.com github 200 {13728219964408208623 12335475901 0x932ba0} 172.90478ms 2017-12-13 16:22:50.324275171 +0100 CET m=+12.509141798 true}
```

#### Computing metrics

This example shows how to compute and print a specific metric given a set of responses. We check here the average response time.

```go
//Suppose data is fed with responses like in the previous example
data := NewSafeData()
met := AvgRespTime{}
res := met.Compute(data.Datas)
fmt.Printf("%s : %s", met.Description(), res.Format(false))
```

This prints `Average response time (ms) : 166.124`.

#### Reporting metrics

This final example shows how to compute and report multiple metrics on multiple websites for a given timeframe. Let's take the same example as before, GitHub website. This example is thread-safe, even is `data` is used is other goroutine.
Here we write metrics formatted with XML in console (usually done in file).

```go
//Suppose data["github"] is fed with responses like in previous examples
data := NewRespMap(1)

//Build reporter : XML format, output in console
rep := NewReporter(DefaultLogger(), XMLFormatter{})

//Metrics to compute
met := []Metric{AvgRespTime{}, Availability{}}

//Compute metrics for the last two minutes
res := (&data).ComputeMetrics(met, 2)

//Write XML results in log file
rep.Report(res)
```

This prints : 

```xml
<report>
	<metrics>
        <website>
                <name>github</name>
        </website>
        <timeframe>2</timeframe>
        <metric>
                <name>averageTime</name>
                <description>Average response time (ms)</description>
                <value>162.115</value>
        </metric>
        <metric>
                <name>availability</name>
                <description>Availability (%)</description>
                <value>100.000</value>
        </metric>
	</metrics>
</report>
```