# API

The whole API provided by pure-elements can be condensed in a set of decorators, lifecycles hooks and rendering methods.

# Decorators

Decorators are a pure compiler-time construction used by pure-elements to collect all the metadata about an element, attributes and methods it might expose, the events it might emit or even the associated stylesheets. Once all the metadata has been collected, all the decorators are removed from the output, so they don't incur any runtime overhead.

* [@Element()](#Element-Decorator) declares a new web component
* @Input() declares an exposed property/attribute
* @Output() declares an exposed public method
* @Listener() listens for DOM events

# Element Decorator

@ Element() is a decorator that designates a TypeScript class as a pure-element. Every pure-element gets transformed into a web component at build time.

```typescript
import { Element, PureElement } from '@PureElements';

@Element({
  tag: 'my-component'
})
export class MyComponent extends PureElement {
  render() {
    return this.html`<div>my component</div>`;
  }
}
```

## Element Options
The @Element() decorator takes one argument, an object literal containing configuration options for the pure-element. This allows each component to be individually configured to suit the unique needs of each project.
Each option, its type, and whether it's required is described below.

### tag
#### Required

#### Type: `string`

#### Details

This value sets the name of the custom element that Pure-elements will create. To adhere to the [HTML spec](https://html.spec.whatwg.org/#valid-custom-element-name), the tag name must contain a dash ('-').

Ideally, the tag name is a globally unique value. Having a globally unique value helps prevent naming collisions with the global `CustomElementsRegistry`, where all custom elements are defined. It's recommended to choose a unique prefix for all your components within the same collection.

#### Example:

```typescript
import { Element, PureElement } from '@PureElements';

@Element({
  tag: 'my-component'
})
export class MyComponent extends PureElement {
  render() {
    return this.html`<div>my component</div>`;
  }
}
```


### css
#### Optional

#### Type: `string`

#### Details

A string that contains inlined CSS instead of using an external stylesheet. The performance characteristics of this feature are the same as using an external stylesheet.

#### Example:

```typescript
import { Element, PureElement } from '@PureElements';
import css from './my-component.element.css';

@Element({
  tag: 'my-component',
  css,
})
export class MyComponent extends PureElement {
 // implementation omitted
}
```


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


# Input Decorator

Props are declared on a component using Pure Element's @Input() decorator, like so:

```typescript
// First, we import Input from '@PureElements'
import { Element, Input, PureElement } from '@PureElements';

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