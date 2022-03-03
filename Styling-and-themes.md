# Preface
This documentation is intended for users/developers who want to contribute new components/themes. It could, however, be useful to know how we write and bundle the CSS rules and themes so any user is welcome to read this document.

Ignite UI for Web Components ships with 4 themes - Bootstrap, Material, Fluent, and Indigo. A theme is a collection of style rules sprinkled with some custom custom CSS properties (CSS variables) to give the built-in component styles some personality. The globally defined CSS variables are declared in the global theme files and are responsible for delivering the color palettes, shadows, typography, and some other global settings such as roundness, spacing, etc. 

The nature of custom web elements(web components) is such that component is a self-contained unit that includes all of its business logic(JavaScript), styles(CSS), and markup(HTML) in a single module. As such all styles related to a specific component need to ship with the component itself. This means that if a component has several themes, those themes will have to be bundled with the component itself.

# Adding styles to a component

Since Ignite UI for Web Components is built with [Lit](https://lit.dev), [standard practices](https://lit.dev/docs/components/styles/) for defining styles still apply.

To add a base stylesheet to your component simply create a file in your component folder named `your-component.base.scss`. This will trigger the creation of a new file in the same folder called `your-component.base.css.ts`, which we can import into our component file.

```ts
// your-component.ts
import { html, LitElement } from 'lit';
import { styles } from './your-component.base.css';

export default IgcTestComponent extends LitElement {
    public static override styles = styles;

    protected override render() {
        return html`<slot></slot>`;
    }
}
```

```scss
// Sample style file for the IgcTestComponent component
// your-component.scss
:host {
    display: block;
    color: red;
}
```

If your component's specification defines that your component will look the same in all four themes, that's it, you're done. You can continue writing your styles in the `your-component.base.scss` file.

In most instances, however, component styles vary greatly from theme to theme. This nessecitates the creation of different files to store the style rules for each theme. Furthermore, it also means that we must determine what theme should be used based on some user configuration. Even worse, some users may want to switch the currently used component theme at runtime. To manage all this Ignite UI for Web Components includes a theming module that allows you to define and switch between themes with ease.

## Dynamic Themes

Given our previous example, if we wanted to defined more than one theme for our Test component, all we have to do is impor the `themes` decorator from the `theming` module and provide it a set of CSS Rules.

If we have more than one theme, it would be nice to put all styles in a new folder called `themes` in the root folder of our component. Then in the `themes` folder, we can create a store the theme files. We already created a file called `your-component.base.scss`. Let's move it to the newly created `themes` folder and create a new `material` theme for our test component.

Create a new file named `your-component.material.scss`. We can store all style rules related to the Material theme in that file. Like before, this will trigger the creation of a new file called `your-component.material.css.ts`. 

Let's import that file and use the newly created material theme in our component.

```ts
// your-component.ts
import { html, LitElement } from 'lit';
import { themes } from '../../theming';
import { styles } from './themes/your-component.base.css';
import { styles as material } from './themes/your-component.material.css';

@themes({ material })
export default IgcTestComponent extends LitElement {
    public static override styles = styles;

    protected override render() {
        return html`<slot></slot>`;
    }
}
```

Note that we imported the `themes` decorator from the `theming` module first. The `themes` decorator expects a configuration object of type [`Themes`](https://github.com/IgniteUI/igniteui-webcomponents/blob/master/src/theming/types.ts#L5) where the key is the name of the theme of type [`Theme`](https://github.com/IgniteUI/igniteui-webcomponents/blob/master/src/theming/types.ts#L3), i.e. `material`, `bootstrap`, `fluent`, or `indigo` and the value is an instance of [CSSResult](https://lit.dev/docs/api/styles/#CSSResult). The styles we imported as `material` from `your-component.material.css.ts` file already have a named export `styles` that is an instance of `CSSResult` and since we renamed `styles` to `material` on import, we can simply pass it to the `themes` decorator as is.

What the `themes` decorator does is it creates an instance of [`ThemingController`](https://github.com/IgniteUI/igniteui-webcomponents/blob/master/src/theming/types.ts) for your component, which in turn takes care of adopting the style rules in each theme you provide it to the existing statically defined styles in your component. This styles adoption happens on component instantiation and on subsequent runtime theme changes. By default the `bootstrap` styles are adopted(if defined). The `material` theme styles defined in our test component will only be adopted once upon configuring `material` as the theme to be used. You can learn more about how component themes are configured later in this document.