## Introduction ##

A Signal is similar to a EventTarget/EventDispatcher or a pub/sub system, the main difference is that each event kind has it's own controller and doesn't rely on strings to call proper callbacks. To know more about differences check the [Wiki page](https://github.com/millermedeiros/js-signals/wiki/Comparison-between-different-Observer-Pattern-implementations).

This implementation is heavily inspired by [Robert Penner's AS3-Signals](https://github.com/robertpenner/as3-signals) but it has a different set of features (some extra features and some missing), some methods also were renamed, the main focus is *custom events* and not replacing *native DOM events*.


## Advantages ##

 - Doesn't rely on strings for subscribing/publishing to event types, reducing chances of error.
 - Arbitrary number of parameters to event handlers; 
 - Convenience methods that usually aren't present on other implementations of the *observer pattern* like:
   - disable/enable event dispatching per event type. 
   - remove all event listeners attached to specific event type.
   - option to automatically remove listener after first execution.
   - **option to bind an execution context** to the event handler, **avoiding scope issues** that are really common in JavaScript.
 - Favor composition over inheritance.
 - Easy do identify which *event types* the object dispatch.


## Table of Contents ##

 * [[Examples]]
 * [[Comparison between different Observer Pattern implementations]]
 * [[Documentation|http://millermedeiros.github.com/js-signals/docs]]