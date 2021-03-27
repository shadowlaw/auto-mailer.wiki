This script uses the [Watchdog](https://pythonhosted.org/watchdog/) library to detect the creation of files. Currently, only types of observers that are supported: [PollingObserver](https://pythonhosted.org/watchdog/api.html#watchdog.observers.polling.PollingObserver) and [Observer](https://pythonhosted.org/watchdog/api.html#module-watchdog.observers). The `DEFAULT_OBSERVER_TYPE` option is used to determine which of the observers to use. 

`DEFAULT_OBSERVER_TYPE` options and descriptions:
| Options  |    Type    | Description  |
|----------|:----------:|--------------|
| POLLING  |   string   |  Once selected the script will poll watch folders |
| NATIVE   |   string   |  Once selected the script will use filesystem events to detect changes |