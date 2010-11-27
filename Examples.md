Few examples on how to use Signals for custom event dispatching, [check the documentation](http://millermedeiros.github.com/js-signals/docs/) for a a full reference of available methods and properties.


### Setup code (required for all examples) ###

```js
  //store local reference for brevity
  var Signal = signals.Signal;
  
  //custom object that dispatch signals
  var myObject = {
    started : new Signal(),
    stopped : new Signal()
  };
```

### Single Listener ###

```js
  function onStarted(param1, param2){
    alert(param1 + param2);
  }
  myObject.started.add(onStarted); //add listener
  myObject.started.dispatch('foo', 'bar'); //dispatch signal passing custom parameters
  myObject.started.remove(onStarted); //remove a single listener
```

### Multiple Listeners ###

```js
  function onStopped(){
    alert('stopped');
  }
  function onStopped2(){
    alert('stopped listener 2');
  }
  myObject.stopped.add(onStopped);
  myObject.stopped.add(onStopped2);
  myObject.stopped.dispatch();
  myObject.stopped.removeAll(); //remove all listeners of the `stopped` signal
```

### Stop Propagation (method 1) ###

```js
  myObject.started.add(function(){
    myObject.started.stopPropagation(); //prevent next listeners on the queue from being executed
  });
  myObject.started.add(function(){
    alert('second listener'); //won't be called since first listener stops propagation
  });
  myObject.started.dispatch();
```

### Stop Propagation (method 2) ###

```js
  myObject.started.add(function(){
    return false; //if handler returns `false` will also stop propagation
  });
  myObject.started.add(function(){
    alert('second listener'); //won't be called since first listener stops propagation
  });
  myObject.started.dispatch();
```

[[Back to Home|Home|]]