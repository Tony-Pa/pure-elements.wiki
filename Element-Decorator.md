@Element() is a decorator that designates a TypeScript class as a pure-element. Every pure-element gets transformed into a web component at build time.

```typescript
import { Element, PureElement } from 'pure-elements';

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
import { Element, PureElement } from 'pure-elements';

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
import { Element, PureElement } from 'pure-elements';
import css from './my-component.element.css';

@Element({
  tag: 'my-component',
  css,
})
export class MyComponent extends PureElement {
 // implementation omitted
}
```
