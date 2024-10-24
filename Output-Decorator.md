Pure elements can emit data and events using the Event Emitter decorator.

To dispatch [Custom DOM events](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Creating_and_triggering_events) for other components to handle, use the @Output() decorator.

```typescript
import { Element, Output, PureElement } from '@PureElements';

@Element({
  tag: 'my-component'
})
export class MyComponent extends PureElement {
  @Output() eventEmiter;
  
  CompletedHandler(data) {
    this.eventEmiter.emit(data);
  }
}
```
The code above will dispatch a custom DOM event called todoCompleted.

The Output(opts: IOutputProps) decorator optionally accepts an options object to shape the behavior of dispatched events. The options and defaults are described below.

```typescript
export interface IOutputProps {
  /**
   * A string custom event name to override the default.
   */
  eventName?: string;
  /**
   * A Boolean indicating whether the event bubbles up through the DOM or not.
   */
  bubbles?: boolean;

  /**
   * A Boolean indicating whether the event is cancelable.
   */
  cancelable?: boolean;

  /**
   * A Boolean value indicating whether or not the event can bubble across the boundary between the shadow DOM and the regular DOM.
   */
  composed?: boolean;
}
```

Example:

```typescript
import { Element, Output, PureElement } from '@PureElements';

...
export class MyComponent extends PureElement {

  // Event called 'myCompleted' that is "composed", "cancellable" and it will bubble up!
  @Output({
    eventName: 'myCompleted',
    composed: true,
    cancelable: true,
    bubbles: true,
  }) todoCompleted;

  completedHandler(data) {
    const event = this.eventEmiter.emit(todo);
    if(!event.defaultPrevented) {
      // if not prevented, do some default handling code
    }
  }
}
```