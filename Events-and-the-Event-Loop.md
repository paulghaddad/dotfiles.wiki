* [Event Loop](#event-loop)
* [Timeouts](#timeouts)

***

# Event Loop

* Has at least two queues, one for macrotasks, another for microtasks.
* Resources:
  * [Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop)

# Timeouts
* `setTimeout`, `clearTimeout`, `setInterval`, `clearInterval`
* Use times to break up long-running tasks so the event queue isn't tied up and the page can re-render throughout the divided up tasks.
* Resources:
  * [setTimeout](https://developer.mozilla.org/en-US/docs/Talk:DOM/window.setTimeout)

# Event Propogation
* Capturing phase (top to bottom) => pass in `true` to `addEventListener`.
* Bubbling phase (bottom to top) => pass in `false` to `addEventListener`.
* In event handlers, `this` refers to the element the handler is registered on. `event.target` is the element the event occurred on and can be different because of event propogation.
* Event delegation: Put a handler on an ancestor element and use event bubbling to perform actions on the decedents.
* Custom events
* To get the event listeners on a DOM node: select it in Chrome, then you can refer to it with `$0`. Then use `getEventListeners($0)` to get a listing of the event listeners on the node.
* Resources
  * [Event propogation](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events)
  * [addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
  * [Custom events](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent)

# Working with events in DevTools
* [getEventListeners](https://developers.google.com/web/tools/chrome-devtools/console/command-line-reference#geteventlistenersobject)
* [monitorEvents](https://developers.google.com/web/tools/chrome-devtools/console/command-line-reference#monitoreventsobject_events)
