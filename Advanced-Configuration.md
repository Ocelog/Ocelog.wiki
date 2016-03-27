A key design idea for Ocelog is that it should provide a toolkit to build the logging pipeline you need, rather than have a lot of behaviour 'baked in'. The main way this is achieved is through very flexible configuration.

Ocelog configurations are actually pipelines of Observables. The logEvents is an [IObservable\<LogEvent\>](https://msdn.microsoft.com/en-us/library/dd990377(v=vs.110).aspx) and you can actually do anything you want with this. In particular  you can use [Reactive Extensions](https://rx.codeplex.com/) to do some very powerful things.

For example using [Select](https://msdn.microsoft.com/en-us/library/system.reactive.linq.observable.select(v=vs.103).aspx) you can transform the LogEvent in any way you want. (This is how all the AddTimestamp, AddTags etc methods are implemented.

[Where](https://msdn.microsoft.com/en-us/library/hh211607(v=vs.103).aspx) allows you to filter which events continue in the pipeline:

    logEvents
        .Where(ev => ev.Level != LogLevel.Info)
        ...

[Buffer](https://msdn.microsoft.com/en-us/library/hh229200(v=vs.103).aspx) chunks the events into groups by time or size. This allows efficient use of transports that have bulk methods.

It's also possible to control the scheduling of the events, and which thread is used to process them using [ObserveOn](https://msdn.microsoft.com/en-us/library/hh211920(v=vs.103).aspx) this can be very useful if you have a transport that is blocking, or if you want to minimise the performance impact of logging on your core application.
