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

