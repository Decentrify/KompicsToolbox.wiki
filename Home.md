Welcome to the KompicsToolbox wiki!

## Simulator (under construction)
Current event types:

1. External Simulator Driver Events - (node create/kill, network change, external msgs to nodes, terminate). They result in new Internal Simulator Driver Events
2. Internal Simulator Driver Events
3. Simulator delayed events - timers and network msgs
4. Application internal events

### BasicSimulator
Only events of type 1, 2 and 3 advance time. Events of type 4 are considered to take 0 simulated time units to execute and you can execute an infinite amount of them per unit of simulated time.
 
### TimedSimulator
A first try at having internal events execution time as well as simulated node parallelism. Events are still executed sequentially, but since now they actually have an execution time, we can only have a finite amount of them executing at same time, depending on the required parallelism.

TimedController
Currently it looks a bit hacky and will soon be refactored to annotations on handlers.

Important:

1. All components receive a TimedControllerBuilder in their init, and are required to call the register method that will give them, their own local TimedController
2. All handlers are required to call the advance method as the first thing happening in the handler. Hidden handlers(Start...) are unfortunately included.
