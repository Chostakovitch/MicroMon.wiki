## Presentation

MicroMon is a micro application written in Go to monitor performance and availabilities of websites. It has been written for an internship application.

It has been built to be easily scalable and quite modular. For example, one could add a new metric by just describing it in code and it will be directly usable, without modifying core code. Also, most of the behavior of MicroMon is specified by the configuration file, allowing flexibility.

Even if the default configuration runs MicroMon in console, a more abstract reporting system has been developed to make computation and reporting of Metrics independent. As an example, an XML formatter with a file writer is available.

This wiki presents the main concepts of MicroMon, justifies choices of implementation, shows how one could easily extends the app and explains how to use it.

MicroMon uses [YAML library for Go](https://github.com/go-yaml/yaml) and a [hacky way to pretty-print XML](https://stackoverflow.com/a/21117347/4384927).

* [How to use MicroMon](https://github.com/Chostakovitch/MicroMon/wiki/Usage)
* [Architecture and implementation details](https://github.com/Chostakovitch/MicroMon/wiki/Architecture)
* [How to extend MicroMon with examples](https://github.com/Chostakovitch/MicroMon/wiki/Proof-of-scalability)
* [Alerting logic test](https://github.com/Chostakovitch/MicroMon/wiki/Testing)
* [What could be improved and how](https://github.com/Chostakovitch/MicroMon/wiki/Improvements)

## Specifications

### Overview

* Create a console program to monitor performance and availability of websites
* Websites and check intervals are user defined
* Users can keep the console app running and monitor the websites

### Stats

* Check the different websites with their corresponding check intervals
  * Compute a few interesting metrics: availability, max/avg response times, response codes count and more…
  * Over different timeframes: 2 minutes and 10 minutes
* Every 10s, display the stats for the past 10 minutes for each website
* Every minute, displays the stats for the past hour for each website

### Alerting

* When a website availability is below 80% for the past 2 minutes, add a message saying that
    “Website {website} is down. availability={availablility}, time={time}”
* When availability resumes for the past 2 minutes, add another message detailing when the alert recovered
* Make sure all messages showing when alerting thresholds are crossed remain visible on the page for historical reasons

### Tests & question

* Write a test for the alerting logic
* Explain how you’d improve on this application design