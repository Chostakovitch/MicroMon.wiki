## Overview

MicroMon is meant to be easily extended, as we try to demonstrate here. We show how to add and use a new configuration field, a new metric and a new hook, along with a new formatter.

We show how to implement the following : 
* [Configuration list field](#adding-a-configuration-parameter)
* [Standard deviation for response time](#adding-a-metric)
* [Watching changes in HTTP code](#adding-a-hook)
* [Create a minimal formatter](#adding-a-formatter)

## Adding a configuration parameter

Suppose we want to provide extra logging, like a warning, when a website responds with a given HTTP code. Maybe we would like to check, let's say `HTTP 301 Moved Permanently`. The user must be able to configure it.

Go to `config.go` file, and add the following to `Config` struct : 
```go
WarningCode int
```

You can now use `warningcode` (**lowercase**) is configuration file. If you want to warn for multiple HTTP codes, just change the line to : 

```go
WarningCodes []int
```

and use in YAML as : 

```yaml
warningcodes:
  - 301
  - 302
  - 404
```

## Adding a metric

Let's say we want to compute standard deviation for response time, for example to detect strong variations (maybe the server have a lot of simultaneous requests, maybe it has a bug...).

Go to `metrics.go` file and add the following code to create the metric logic : 

```go
type StrdDev struct{}

func (StrdDev) Compute(data []MetaResponse) Result {
	avg := AvgRespTime{}.Compute(data).(MetricFloat)
	v := float64(0)
	for _, r := range data {
		v += math.Pow(float64(r.RespDuration)/float64(time.Millisecond)-float64(avg), 2)
	}
	v = v / float64(len(data))
	return MetricFloat(math.Sqrt(v))
}

func (StrdDev) Description() string {
	return "Standard deviation of response time"
}

func (StrdDev) Name() string {
	return "standardDev"
}
```
As you can see, we just add a `StdrDev` which implements `Metric` and which computes standard deviation the classic way.

Now, if you want to be able to specify the standard deviation in YAML file, add the following to `GetMetric()` method : 

```go
case "strdDev":
	return StrdDev{}, nil
}
```

You can now use the metric. Try the example below.

* Minimal configuration file, notice the `metrics` field : 

```yaml
websites:
  github:
    url: https://github.com/
    interval: 1

metrics:
  - strdDev
```

* Run the command. We get this results after 20 minutes : 

```
[MicroMon] 2017/12/13 18:28:03 Reporting computed metrics :
=== github (last 2 minutes) ===
	Standard deviation of response time : 85.744
[MicroMon] 2017/12/13 18:28:03 Reporting computed metrics :
=== github (last 10 minutes) ===
	Standard deviation of response time : 132.441
[MicroMon] 2017/12/13 18:28:03 Reporting computed metrics :
=== github (last 60 minutes) ===
	Standard deviation of response time : 112.050
```

We can conclude than GitHub response time is quite stable at the time.

## Adding a hook

Let's add a hook which warns the user when a website HTTP response code changes. More precisely, we talk about the code which has the greatest occurrence. For example, if `HTTP 404 Not Found` are suddenly issued in great quantity, we want to report it without affecting the metric reporting itself. 

Go to the `hooks.go` file and add the following code the create the hook logic : 

```go
type CodeHook struct{}

func (CodeHook) GetHook(conf Config) Hook {
	codes := make(map[string]string, 0)
	return func(metrics []WebMetrics) string {
		//For each website
		for _, s := range metrics {
			var maxCode string
			//Find CodeCount metric
			for _, m := range s.Metrics {
				//Compute maximum code count
				if _, ok := m.Source.(CodeCount); ok {
					maxCount := 0
					counts := m.Output.(MetricMap)
					for k, c := range counts {
						if value, ok := c.(MetricInt); ok && int(value) > maxCount {
							maxCount = int(value)
							maxCode = k
						}
					}
				}
			}
			//If maximum code count changed, issue a warning and update value
			if v, ok := codes[s.WebsiteName]; ok {
				if v != maxCode {
					log.Printf("Warning : HTTP code from website %v has changed from %s to %s!\n", s.WebsiteName, v, maxCode)
					codes[s.WebsiteName] = maxCode
				}
			} else {
				codes[s.WebsiteName] = maxCode
			}
		}
		return ""
	}
}
```

Well, this is pretty much ugly code because we need to cast `Metric` and `Result`, but this is just the hook logic. If you want to be able to specify the hook in YAML file, add the following code to `GetHook()` methods : 

```go
case "code":
	return CodeHook{}.GetHook(conf), nil
}
```

That's it ! Let's test if it works as expected. 

* Build a dummy local web server which starts by responding with `200` code, and after 10 seconds, switches to `404` code.
```go
changeCode := false
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
	if changeCode {
		w.WriteHeader(http.StatusNotFound)
	} else {
		w.WriteHeader(http.StatusOK)
	}
})

srv := &http.Server{Addr: ":8080"}
go func() {
	srv.ListenAndServe()
}()

defer srv.Close()
time.AfterFunc(10*time.Second, func() {
	changeCode = true
})
```
* Minimal configuration file, notice the `hooks` field : 
```yaml
websites:
  localhost:
    url: http://localhost:8080
    interval: 1

metrics:
  - codeCount

hooks:
  - code
```

* After 20 seconds, you will see the following message : 
```
2017/12/13 19:00:09 Warning : HTTP code from website localhost has changed from 200 to 404!
```

Returning to `200` code will also issue this kind of warning.

## Adding a formatter

Maybe you find that the default formatter is too verbose and you want to implement a minimal formatter.
Just add the following code to `report.go` : 

```go
type MinimalFormatter struct{}

func (MinimalFormatter) Prefix() string {
	return "\n---\n"
}

func (MinimalFormatter) Suffix() string {
	return "---\n"
}

func (MinimalFormatter) Single(m WebMetric) string {
	return fmt.Sprintf("%v %v\n", m.Source.Name(), m.Output.Format(true))
}

func (f MinimalFormatter) Multiple(m WebMetrics) string {
	res := fmt.Sprintf("%s (%d)\n", m.WebsiteName, m.Timeframe)
	for _, v := range m.Metrics {
		res += "\t" + f.Single(v)
	}
	return res
}
```

To be able to use the minimal formatter in YAML file, add the following to the `GetReporter()` method of `config.go`, in the `switch conf.Format` statement : 
```go
case "minimal":
	f = MinimalFormatter{}
```

This is this, let's try it.

* Example configuration file, notice the `format: minimal` field : 
```yaml
websites:
  github:
    url: https://github.com/
    interval: 1
  google:
    url: https://google.com
    interval: 2

metrics:
  - averageTime
  - maxTime

format: minimal
```

* After a few minutes, we get the following reporting for two timeframes (2 and 10 minutes) : 
```
[MicroMon] 2017/12/13 19:30:40 
---
github (2)
	averageTime 148.232
	maxTime 478.729
google (2)
	averageTime 83.607
	maxTime 118.201
---
[MicroMon] 2017/12/13 19:30:40 
---
github (10)
	averageTime 148.633
	maxTime 526.445
google (10)
	averageTime 84.578
	maxTime 166.071
---
```

* If you wants to remove the log header, just create a `GetMinimalLogger()` function in `report.go` which returns a `*log.Logger` without prefix or timestamp, and make it usable from configuration adapting the same steps we used.