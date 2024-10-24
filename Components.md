# API

The whole API provided by pure-elements can be condensed in a set of decorators, lifecycles hooks and rendering methods.

# Decorators

Decorators are a pure compiler-time construction used by pure-elements to collect all the metadata about an element, attributes and methods it might expose, the events it might emit or even the associated stylesheets. Once all the metadata has been collected, all the decorators are removed from the output, so they don't incur any runtime overhead.

* [@Element()](Element-Decorator) declares a new web component
* [@Input()](Input-Decorator) declares an exposed property/attribute
* [@Output()](Output-Decorator) declares an exposed public method
* [@Listener()](Listener-Decorator) listens for DOM events


## Embedding or Nesting Elements

Components can be composed easily by adding the HTML tag to the `render` method. Since the components are just HTML tags, nothing needs to be imported to use a pure element within another pure element.

Here's an example of using a component within another component:

```typescript
import { Element, Input, PureElement } from '@PureElements';

@Element({
  tag: 'my-inner-component'
})
export class MyComponent extends PureElement {
  @Input()
  data: { header?: string; text?: string } = {};

  render() {
    return this.html`<h2>${this.data.header}</h2><div>${this.data.text}</div>`;
  }
}
```
```typescript
import { Element, PureElement } from '@PureElements';

@Element({
  tag: 'my-parent-component'
})
export class MyParentComponent extends PureElement {
  data = { header: 'Header of the component'; text: 'Supporting text' };

  render() {
    return this.html`
<div>
  <my-inner-component data="${this.data}"
</div>`;
  }
}
```

The my-parent-component includes a reference to the my-inner-component in the render() method.

