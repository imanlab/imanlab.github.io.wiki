The icons package used for the IML website is called [FontAwesome](https://fontawesome.com).

You can find a list of all icons [here](https://fontawesome.com/v5.15/icons?d=gallery&p=2&s=brands,solid&m=free). Note that only icons in the "solid" and "brands" category can be used without a paid account and not all of them, so you should use the correct filter when looking for new icons.

This is the syntax to include an icon in a webpage:

```html
<i class="fas fa-lg fa-user" title="User profile"></i>
```

- Category class (required): should be `fas` or `fab` for icons in the solid or brands categories, respectively. To know which category an icon is in you search for the icon in the [FontAwesome website](https://fontawesome.com/v5.15/icons?d=gallery&p=2&s=brands,solid&m=free), click on it and look at the code provided by "Start using this icon".
- Size class (optional): you can read more about that [here](https://fontawesome.com/v5.15/how-to-use/on-the-web/styling/sizing-icons). it's a custom class to make the icon bigger or smaller.
- Icon name (required): should simply be `fa-icon-name`.
- Title (required to meet accessibility criteria): a brief description of the icon. It will be used when it's not possible to show the icon (e.g. with screen readers) and is shown in a tooltip when hovering the icon.

Note: icons can be colored as if they were a text element, using classes or directly CSS styling.

If you want to learn more about FontAwesome icons this is their [official documentation](https://fontawesome.com/v5.15/how-to-use/on-the-web/referencing-icons/basic-use).