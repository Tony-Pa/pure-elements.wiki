@Listener() is a decorator that is applied to a method of a pure element. The decorator accepts two arguments, the name of an `event` to listen and `element` on what that event should be triggered. A method decorated with @ Listener() will automatically run when its associated event be triggered on associated element.

#### Example:

```typescript
import { Element, Listener, PureElement } from '@PureElements';

@Element({
  tag: 'my-component'
})
export class MyComponent extends PureElement {
  @Listener('click', 'div')
  onClick(event: Event, element: HTMLElement) {
    console.log(event, element);
  }

  render() {
    return this.html`<div>my component</div>`;
  }
}
```