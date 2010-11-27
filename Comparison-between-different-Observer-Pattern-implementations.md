The comparisson below is just about the basic features of subscribing to an event type, dispatching and removing an event listener. It isn't based on available features but on differences between each concept and pros and cons of using each one. 

### Event Target / Event Dispatcher ###

 - Each Object that dispatches custom events needs to inherit from an EventTarget/EventDispatcher object or implement the proper interface.
 - Use strings to identify the event type.
 - DOM2/DOM3 Events are based on this principle.

#### Code sample ####

```javascript
  myObject.addEventListener('myCustomEventTypeString', handler);
  myObject.dispatch(new Event('myCustomEventTypeString'));
  myObject.removeEventListener('myCustomEventTypeString', handler);
```

#### Pros ####

 - You have total control of the *target object* and make sure you are listening only to the events dispatched by the specific target.
 - Can dispatch arbitrary event types without modifying the target object.

#### Cons ####
   
 - Favors inheritance over composition.
 - Uses strings to identify event types, prone to typo errors and autocomplete doens't work properly.


### Publish / Subscribe ###

 - Uses a single object to *broadcast messages* to multiple *subscribers*.
 - Use strings to identify the event type.

#### Code sample ####

```js
  globalBroadcaster.subscribe('myCustomEventTypeString', handler);
  globalBroadcaster.publish('myCustomEventTypeString', paramsArray);
  globalBroadcaster.unsubscribe('myCustomEventTypeString', handler);
```

#### Pros ####

 - Any object can publish/subscribe to any event type.
 - Light-weigth.
 - Easy to use.
 
#### Cons ####

 - Any object can publish/subscribe to any event type. *(yeap, it's pro and con at the same time)*
 - Uses strings to identify event types (error prone and no auto-complete).


### Signals ###

 - Each event type has it's own controller.
 - Doesn't rely on strings for event types.

#### Code sample ####

```js
  myObject.myCustomEventType.add(handler);
  myObject.myCustomEventType.dispatch(param1, param2, ...);
  myObject.myCustomEventType.remove(handler);
```

#### Pros ####

 - Doesn't rely on strings.
   - auto-complete works properly.
   - easy do identify wich *signals* the object dispatch.
   - less error prone.
 - Granular control over each listener and event type (easily).
 
#### Cons ####

 - Can't dispatch arbitrary events. *(which is also a pro in most cases)*
 - Each event-type is an object member. *(which is also a pro in most cases)*


[[Back to Home|Home|]]