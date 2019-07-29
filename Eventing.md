Proper event loops for OpenComputers. Among other stuff. Basically just asynchronous stuff.

# Table of Contents
+ [Example](#example)
+ [Promise](#promises)
+ [EventEmitter](#eventemitter)
+ [Timer](#timer)
+ [EventLoop](#eventloop)
+ [async/await](#asyncawait)

## Example
```lua

local eventing = require('eventing')

-- initialize an event loop
local loop = eventing.EventLoop:create()

local async = eventing.async
local await = eventing.await
-- define an asynchronous sleep() that can be awaited
local function sleep(seconds)
  -- create a new promise
  local promise = eventing.Promise:create()
  -- create a new timer that will fire after given time
  local timer = eventing.Timer:setTimeout(function()
    -- resolve promise when timer fires
    promise:resolveDeferred()
  end, seconds)
  -- attach timer to loop
  loop:attachTimer(timer)
  -- return the promise that was created
  return promise
end

-- asynchronously wait 3 seconds, then print
local yay1 = async(function()
  await(sleep(3))
  print('waited for 3 seconds')
end)

-- asynchronously wait 5 seconds, then print
local yay2 = async(function()
  await(sleep(5))
  print('waited for 5 seconds')
end)

-- log all signals the system has given us
loop.signals:addGlobalListener(function(...)
  print(...)
end)

-- exit this program when ctrl+c is received
loop.signals:on('interrupted', function()
  loop:stop()
end)

loop:setImmediate(function()
  print('press ctrl+c to exit')
  -- the following 2 functions will not block since they immediately start asynchronously sleeping
  yay1()
  yay2()
end)

-- start the event loop, will block until stop() is called
loop:start()
print('done!')
```

## Promise
Represents value(s) that don't exist yet but will either exist (done) or fail to exist (catch) in the future. Similar to JavaScript promises. The author may or may not have missed `Promise.defer()` in JavaScript.

### Properties

#### Promise.complete *boolean*
Whether or not the promise has either resolved or rejected.

#### Promise.resolved *boolean*
Whether the promise has been resolved (success).

#### Promise.rejected *boolean*
Whether the promise has been rejected (error).

#### Promise.value *any*
Packed (`table.pack()`) result of the promise if it was resolved, or the error if it was rejected.

### Static methods
#### Promise.resolve(*any* ...): *Promise*
Returns a resolved promise with the given value(s).

#### Promise.reject(*any* err): *Promise*
Returns a rejected promise with the given error.

### Methods
#### Promise:create(**function* fn): *Promise*
Creates a new function. If the parameter fn was passed, it will be called with the arguments (*function* resolve, *function* reject) which will resolve the promise with value(s) or reject it with an error, respectively. If an error is thrown in that function, the promise will be rejected with that error.

#### Promise:resolveDeferred(*any* ...)
Resolves the promise with given value(s).

#### Promise:rejectDeferred(*any* err)
Rejects the promise with the given error.

#### Promise:done(*function* fn): *Promise*
Registers a function to be called when the promise is resolved. The called function will receive the value(s) of the promise as argument(s). Can be chained. Unlike JavaScript, the given function is not called 1 tick after, as promises are not associated with an event loop and can function without one running. The return value is a promise with the return value of the given function, or an error if the function errored. If the given function returns a Promise, then the promise returned from this method will resolve or reject that promise as necessary.

#### Promise:catch(*function* fn): *Promise*
Same as above, except registers an error handler instead.

## EventEmitter
Obviously ripped off from Node.js. Does pretty much the exact same thing, too.

### Properties
#### EventEmitter._events: *table*
Table of registered event listeners.

#### EventEmitter.globalListeners: *table*
List of event listeners registered to fire with any event.

### Methods
#### EventEmitter:on(*string* event, *function* fn)
Registers an event listener for a specific event. Given function will be called with arguments that were given when the event was fired.

#### EventEmitter:emit(*string* event, *any* ...)
Fires an event with given arguments.

#### EventEmitter:removeListener(*string* event, *function* listener)
Removes a previously added listener.

#### EventEmitter:removeAllListeners(**string* event)
Removes all listeners attached to an event if an event is given, otherwise removes all listeners for all events.

#### EventEmitter:addGlobalListener(*function* fn)
Adds a global event listener, which will be called with the name of the event and any arguments passed for every event that is emitted.

#### EventEmitter:removeGlobalListener(*function* fn)
Removes a previously added global listener.

## Timer
It's like asynchronous `os.sleep()` that also doesn't eat all of your events. How useful!

Created timers must be attached to a running event loop, or they will not be fired. Timeouts are in seconds. Timers start counting when they are created, not when they are attached to an event loop.

### Properties
#### Timer.loop: *EventLoop*
The event loop of which the timer is attached to.

#### Timer.interval: *number*
If the timer is set to repeat, the interval between calls.

#### Timer.expire: *number*
The time that the timer will expire.

#### Timer.callback: *function*
Function that will be called when the timer expires.

### Methods
#### Timer.setTimeout(*function* fn, *number* timeout)
Sets a one-time timer where the given function will be called after `timeout` seconds pass.

#### Timer.setInterval(*function* fn, *number* interval)
Sets a repeating timer where the given function will be called every `interval` seconds.

## EventLoop
An event loop. Will yield.

### Properties
#### EventLoop.timers: *LinkedList*
Sorted linked list where the timers expiring the soonest are first. 

#### EventLoop.immediate: *table*
List of setImmediate callbacks which will be called during the next tick of the event loop.

#### EventLoop.polling: *table*
List of polling functions called during every tick of the event loop to poll for things and do stuff accordingly.

#### EventLoop.coroutines: *table*
List of coroutines that will be resumed every event loop tick until they stop running.

#### EventLoop.signals: *EventEmitter*
EventEmitter for signals received by the loop.

#### EventLoop.run: *boolean*
Whether or not the event loop should continue. When set to false, `EventLoop:start()` will return after the current tick ends.

### Methods
#### EventLoop:attachTimer(*Timer* timer)
Attaches a timer to the event loop.

#### EventLoop:detachTimer(*Timer* timer)
Detaches a timer from the event loop. Timeout function of that timer will no longer be called.

#### EventLoop:setImmediate(*function* fn)
Registers given function to be called the next tick of the event loop.

#### EventLoop:addCoroutine(*coroutine* co)
Adds coroutine to event loop coroutine list. Given coroutine will be resumed every tick of the event loop until it ends. 

#### EventLoop:addPollingFunction(*function* fn)
Adds given polling function to the list of polling functions. Polling functions will be called every tick of the event loop to poll for things. Of course, the given function isn't required to poll for things, but polling is a suggested use.

#### EventLoop:removePollingFunction(*function* fn)
Removes a previously added polling function.

#### EventLoop:stop()
Stops the event loop after the current tick.

#### EventLoop:start()
Starts the event loop. Will block until `EventLoop:stop()` is called.

## async/await
Who doesn't like async/await?

#### async(*function* fn): *function*
Functions must be wrapped with `async()` in order to use `await()`. Such functions are "converted" into async functions, which return a promise and support pausing. The value of the returned promise is the value that was returned from the async function, or an error if the function threw.

#### await(*Promise* promise): *boolean* ok, *any* ...
Pauses the current async function and waits until the given promise either resolves or rejects. Return signature is the same as that of `pcall()`: `ok` is true if nothing went wrong and the remaining values are returned from the promise; `ok` is false if the promise threw an error and the next value is the error that was thrown. Can only be used inside an async function.
