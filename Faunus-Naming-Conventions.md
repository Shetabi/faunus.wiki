# ReactJs Naming Conventions

## Basic Rules

* Only include one React component per file.
* * However, multiple [Stateless, or Pure, Components](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions) are allowed per file. eslint: [react/no-multi-comp](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md#ignorestateless).
* Always use JSX syntax.
* Do not use React.createElement unless you’re initializing the app from a file that is not JSX.
[react/forbid-prop-types](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/forbid-prop-types.md) will allow arrays and objects only if it is explicitly noted what array and object contains, using arrayOf, objectOf, or shape.


1. ## Extensions
Use .jsx extension for React components. eslint: [react/jsx-filename-extension](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md)

2. ## Reference Naming
Use PascalCase for React components and camelCase for their instances. eslint:https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md
example:

`import ReservationCard from './ReservationCard';`

`const reservationItem = <ReservationCard />;`

3. ## Component Naming
Use the filename as the component name. For example, `ReservationCard.jsx` should have a reference name of ReservationCard. However, for root components of a directory, use `index.jsx` as the filename and use the directory name as the component name:

`import Footer from './Footer';`

4. ## Props Naming 

Avoid using DOM component prop names for different purposes. 

Why? People expect props like style and className to mean one specific thing. Varying this API for a subset of your app makes the code less readable and less maintainable, and may cause bugs.

`//don't use classname or style for variant`

`<MyComponent variant="fancy" />`

5. ## Declaration

Do not use displayName for naming components. Instead, name the component by reference.

`// bad`

`export default React.createClass({`

  `displayName: 'ReservationCard',`

  `// stuff goes here`

`});`

`// good`

`export default class ReservationCard extends React.Component {`

`}`

6. ## Alignment

Follow these alignment styles for JSX syntax. eslint:

[react/jsx-closing-bracket-location](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md) 

[react/jsx-closing-tag-location](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-closing-tag-location.md)


. . . to be continued

## References
airbnb: https://github.com/airbnb/javascript/tree/master/react#naming 

eslint: [react/jsx-filename-extension](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md)

eslint:https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md