Props are declared on a component using Pure Element's @Input() decorator, like so:

```typescript
// First, we import Input from '@PureElements'
import { Element, Input, PureElement } from 'pure-elements';

@Element({
  tag: 'my-component'
})
export class MyComponent extends PureElement {
  @Input() header: string;

  render() {
    return this.html`<h2>${this.header}</h2>`;
  }
}
```
In the example above, @Input() is placed before (decorates) the name class member, which is a string. By adding @Input() to name, Pure Elements will expose name as an attribute on the element, which can be set wherever the component is used:

```html
<my-component header="Hello World!"></my-component>
```