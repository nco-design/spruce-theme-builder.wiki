You will notice that the icons in the `assets/` folder have different colors from the ones in the `builds/` export folder. This is because each project can use its own `source palette`.
A `source palette` is simply a collection of `#hex color codes`, they are referenced in `/projects/themes/debug-theme/source-palette.json`.

By default, the JSON file looks like this :

```json
{
  "primary-color-source": "#e5e5e5",
  "primary-dark-color-source": "#cccccc",
  "secondary-color-source": "#808080",
  "secondary-dark-color-source": "#666666",
  "accent-color-source": "#ff0000",
  "background-color-source": "#0d0d26"
}
```

This means that Spruce Theme Builder will look at your project and replace the colors of an icon if the icon uses one of these 6 colors.

> But what will my icon look like in the end ?

Good question. And the answer is in the file `/projects/themes/my-theme/palettes/palette-name.json`
The palette file looks very similar :

```JSON
{
  "palette-name": "my-palette",
  "description": "Description",
  "Author": "Me",
  "properties": {
    "bg-color": "#681014",
    "primary-color": "#ec8379",
    "primary-dark": "#981a1e",
    "secondary-color": "#981a1e",
    "secondary-dark": "#981a1e",
    "accent-color": "#ff7869"
  }
}
```

To understand the final color of the icon (once the theme is exported), you need to know that the builder uses a simple conversion table.

- `primary-color-source` is converted to `primary-color` ; going from `#e5e5e5` to `#981a1e`.
- `secondary-color-source` is converted to `secondary-color`.
- etc.

> I don't like the look of the project with the source colors

Great ! You can absolutely edit the file and use colors of your liking. If you want to share your projects with others, include your `source-palette` and it will be ready-to-use.
