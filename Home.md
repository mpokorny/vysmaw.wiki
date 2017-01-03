# Introduction

Welcome to the vysmaw wiki!

Here you can find descriptions of the inner workings of the [_vys_ system](https:wiki/vys-architecture), by which a visibility stream is made available to applications; the [_vysmaw_ library](https:wiki/vysmaw-design), providing access to that visibility stream for applications; and [_vysmaw_ usage](https:wiki/vysmaw-usage) at the VLA.

# Design goals

## _vys_

* Minimize effects on performance of the _vys_ producers
* Introduce no opportunity for _vys_ consumers to affect robustness of _vys_ producers
* No dependency of _vys_ producer configuration and functionality on any active or inactive _vys_ consumers

## _vysmaw_

* High throughput
* Low latency
* Independence of application processes, on shared as well as distinct nodes
* Minimize real-time constraints in applications
