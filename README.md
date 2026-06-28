# what-is-event-loop-in-nodejs

# What does it solve?
Allows Node.js to perform non-blocking I/O operations by offloading operations to the system kernel whenever possible.

# How does it work?
```
   ┌───────────────────────────┐
   │           timers          │
   └─────────────┬─────────────┘
                 │
                 v
   ┌───────────────────────────┐
┌─>│     pending callbacks     │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────┴─────────────┐      │   incoming:   │
│  │           poll            │<─────┤  connections, │
│  └─────────────┬─────────────┘      │   data, etc.  │
│  ┌─────────────┴─────────────┐      └───────────────┘
│  │           check           │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │      close callbacks      │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤           timers          │
   └───────────────────────────┘
```
Each phase have it own callbacks queue, V8 check queue and stack, and execute until queue is exhausted or reach a number of tasks or reach time thresholds.

- Timers - responsible for callback by setTimeout() and setInterval()
- Pending callbacks - responsible for callback being deferred from previous loop
- Idle, Prepare - internal Node.js, we don't need to care
- Poll - responsible for callbacks related to I/O like read file, receive internet request, .etc
- Check - for callback with setImmediate()
- Close callbacks - for event 'close' or destroy

- Special - process.nextTick() and Promise. They using Microtask Queue / NextTick Queue, they are the most priority Queue.

# FAQ

# References
https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick