Every component is stored as a [single file component](https://vuejs.org/v2/guide/single-file-components.html) and contains its own markup, logic, and styling. The filename is the name of the component.

### Types of components

**Atomic components** (`components/atomic/`) are the smallest building blocks of the website. They can't be further
broken down and should not include other components. Any HTML tag that is not a wrapper should only be
used in atomic components. Whenever possible an atomic component should be internally replaced with a semantically equivalent HTML tag, e.g. `<Paragraph>` should be transpiled into `<p>`.

**Molecular components** (`components/molecular/`) combine multiple atomic components into a reusable group.

**Pages** (`pages/`) are components that have their own route. Their path inside the pages directory should be the same as their URL path.

Components that are only meaningful in the context of a certain page should be located in `pages/<pagename>/`.

There are [[helper classes|Component-Helper-Classes]] for atomic and molecular components in `components/sharedScripts/`. They provide common logic, help to debug and enforce style guidelines. The component definition is passed to the helper class as a constructor argument, i.e. `new Atomic({ name: 'Component', types: ['a', 'b', 'c'] })`.
For an example see [Header class](https://github.com/eutopia-platform/frontend/blob/master/src/components/atomic/Header.vue).

### Styling

The component styles are written in SCSS. Styles that affect multiple components (colors, font size, shadows, etc.) are in `components/sharedStyles/`. They are class-agnostic and have to be imported into the component. E.g. `.component { @include colorScheme('neutral'); }` for applying colors.

Any other styling inside the components should be specific to that component alone. Avoid styling components externally whenever possible.

### Type-Properties

A component can have multiple types. Those should be defined as boolean properties of the corresponding Vue component — opposed to having one String as style property that can take different values. This way the type can be specified in the markdown like `<Header primary>`. To enforce that only one type-property is passed to the component, simplify debugging and binding different tags to different types, you can use one of the component helper classes.
