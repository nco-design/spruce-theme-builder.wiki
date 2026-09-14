Spruce Theme Builder comes with read-to-use themes for you to tweak, edit and experiment.
If you ever break anything, you can always download the example from the repository once more.

Before creating your own theme, I recommend that you first learn how to build a project for a front-end. This will show you the available options available for each project.

# Building a theme

> [!NOTE]
> Spruce Theme Builder comes with a build assistant that will help you during the process.

Start by opening a terminal at the root of `spruce-theme-builder`. Then type :

```
node build-theme
```
You will see a list of available `theme projects` :
```
Spruce Theme Builder


Choose a theme:
  1. debug-theme
  2. example-theme
Choice: 
```
Simply select `example-theme` by typing `1` and `ENTER`. 
Then, the assistant will ask about a `frontend` option.

```Choose a frontend:
  1. onionos
  2. spruceos
Choice: 
```
Let's choose spruceos for this demonstration. Type `2` and `ENTER`.
The assistant will now show you available palettes.

```
Choose a palette:
  1. All palettes
  2. autumn-nights
  3. blue-pearl
  4. emerald-green
  5. pink-pearl
  6. retro-grey
  7. ruby-red
  8. snowy-peak
Choice: 
```

As you can see, each `theme project` can be exported in different color palette. The icons and layout will remain the same, only the colors will change. The builder also lets you export multiple palettes at once. Let's choose only one palette for this example and continue. I will choose `emerald-green` for this example.

```
Choose an icon pack:
  1. example-pack
Choice: 
```

Icon packs contain all the icons for your emulators and apps. They are in a separate folder. This lets you pick any `icon pack` for your build. Only one example pack is included in the repository so we will use this one for this exercise.

```
Include optional 720p assets? [y/N] 
```

Lastly, the assistant will ask you about `build options`. SpruceOS is compatible with 480p devices and 720p devices. Therefore, the builder lets you export extra assets for 720p devices if you wish. Just type `y` and `ENTER` if you want to export the extra assets.

# Finding your export

Every built project is exported in `/builds/frontend-name/theme-name-palette-name`.
After completing this example you should find your theme in `build/spruceos/example-theme-emerald-green`.

This folder can now be copied on your device's SD card, in the `Themes/` folder.

## Next

[Create your first theme →](Create-your-first-theme)

