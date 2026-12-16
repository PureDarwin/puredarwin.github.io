# Themes

The look of the desktop comes from a theme: the colours, sizes, corner radii and fonts
AppKit draws windows and controls with, and the art of some parts of the menu bar, the
Dock and Finder. A theme is a property list file. You can write one with any text
editor.

Theming is new and only partly finished. This page describes what the code reads today.
Anything a theme doesn't set keeps its usual look, so a small theme is a valid theme.

## Where Themes Live

The theme in use is `/System/Library/Themes/Default.plist`. AppKit reads it once, when an
app starts, so every app that draws with AppKit takes it: Finder, the menu bar, the Dock,
Settings and the other apps. The file that ships with the system only sets the colours
of a few older parts. Most of the default look is built into AppKit itself, in
`NSInterfaceTheme.m`.

There's no setting for choosing a theme yet. To use your own, you replace the default
theme file, as described in [Installing a Theme](#installing-a-theme).

A theme can also be a folder named `Default.theme` with the property list inside it as
`Info.plist`. AppKit looks for that folder in `~/Library/Themes`, then `/Library/Themes`,
then `/System/Library/Themes`, and uses the first one it finds before it falls back to
`Default.plist`. A folder theme may carry pictures, icons and fonts as well. See
[Folder Themes](#folder-themes).

## The Format

A theme is a dictionary. Its keys are:

| Key | Type | What it holds |
| --- | --- | --- |
| `metrics` | dictionary of numbers | Sizes, such as the title bar height and corner radii |
| `colors` | dictionary of colours | Named colours, and any system colour by its name |
| `fonts` | dictionary of strings | Font names for the system font, the bold system font, menus and box titles |
| `effects` | dictionary of dictionaries | Fills, gradients, borders and shadows drawn for a part |
| a part name, such as `dockBackground` | dictionary | A simple fill, gradient or picture for that part |
| `inherits` | string | Another theme this one builds on |

### Colours

A colour is a string of three or four numbers from 0 to 1, red, green, blue and an
optional alpha, separated by spaces. `"0.2 0.4 0.8"` is a blue, `"0 0 0 0.5"` is a
half-transparent black. A colour that doesn't parse is ignored, and the part falls back
to its usual look.

A colour may also be a dictionary with a `light` and a `dark` string. The `dark` one is
used when the appearance is Dark (**Settings** > **Appearance** > **Theme**), the `light`
one otherwise.

Inside `effects`, a colour may be `@` followed by the name of another colour of the
theme, such as `@accent`.

### Parts and States

A part is a piece of the interface the theme can draw, such as `pushButton` or
`dockBackground`. Many parts have states, written after a dot: `checkBox.on.pressed`,
`titleBar.inactive`. AppKit looks for the most specific name first and drops a state at a
time from the end, so `checkBox.on.pressed` falls back to `checkBox.on`, then to
`checkBox`. Each name is tried with `.dark` added first when the appearance is dark, so
`pushButton.dark` is the push button in dark mode.

When the theme has no art for a disabled state, AppKit draws the normal art at half
opacity. A part the theme doesn't mention at all is drawn the usual way.

There are two ways to give a part its look. A part key at the top level holds a
simple shape:

| `type` | Other keys | What it draws |
| --- | --- | --- |
| `fill` | `color`, `border`, `radius` | A filled rectangle with an optional border and rounded corners |
| `gradient` | `colors` (two or more), `angle` (degrees, 270 is top to bottom), `border`, `radius`, `topHighlight`, `bottomBorder` | A gradient |
| `image` | `file`, `insets` (left, right, top, bottom), `tile` | A picture, stretched outside its insets, or tiled |
| `style` | the effects keys below | The same as an `effects` entry |

An entry under `effects` with the part's name draws the part from these keys. It can also
add to a part that already has a picture.

| Key | Type | What it does |
| --- | --- | --- |
| `fill` | colour | Fills the shape |
| `gradient` | dictionary with `colors`, optional `locations` and `angle` | Fills the shape with a gradient, up to 16 colours |
| `radius` | number | Corner radius |
| `border` | dictionary with `color` and `width` (1 if left out) | An outline |
| `shadow` | dictionary with `color`, `blur` and `offset` (two numbers) | A shadow under the shape |
| `innerShadow` | same as `shadow` | A shadow inside the shape |
| `glow` | dictionary with `color` and `blur` | A shadow with no offset, white with a blur of 4 if left out |
| `opacity` | number from 0 to 1 | Draws the whole part this transparent |
| `blend` | `multiply`, `screen`, `overlay`, `darken`, `lighten`, `plusLighter`, `softLight` or `hardLight` | Blend mode |
| `insets` | four numbers, left, right, top, bottom | Draws the part smaller than its frame |
| `glyph` | dictionary with `name`, `color`, `width`, `scale` | A small mark on top: `check`, `dash`, `minimize`, `dot`, `circle`, `chevronUp`, `chevronDown`, `chevronLeft`, `chevronRight`, `arrowsUpDown`, `close`, `zoom` or `question` |
| `transition` | dictionary with `duration` (seconds) and `curve` (`linear`, `easeIn`, `easeOut` or `easeInOut`) | Fades between states instead of switching at once |
| `textShadow` | shadow dictionary | For `buttonTitle` and `desktopLabel`, a shadow under the text |
| `height`, `padding`, `fontSize` | numbers | For button parts, the button's height, its side padding and its title size |

## Key Reference

### Metrics

Sizes are in points. A metric that isn't set keeps the default below. A default of 0
means the feature is off, or the built-in size is used.

| Key | Default | What it changes |
| --- | --- | --- |
| `windowTitleBarHeight` | 28 | Height of a normal title bar |
| `windowUnifiedTitleBarHeight` | 52 | Height of a title bar merged with a toolbar |
| `windowCompactTitleBarHeight` | 38 | Height of a compact merged title bar |
| `windowCornerRadius` | 10 | Window corner radius |
| `sheetCornerRadius` | 10 | Sheet corner radius |
| `sheetCentred` | 1 | Whether sheets are centred on their window |
| `windowControlDiameter` | 12 | Size of the close, minimise and zoom buttons |
| `windowControlSpacing` | 8 | Space between those buttons |
| `windowControlInset` | 8 | Their distance from the left edge |
| `windowControlInsetUnified` | 20 | The same, in a merged title bar |
| `windowControlInsetCompact` | 13 | The same, in a compact merged title bar |
| `windowUnifiedTitleX` | 91 | Where the title starts in a merged title bar |
| `windowCompactTitleX` | 80 | Where the title starts in a compact one |
| `windowTitleFontSize` | 13 | Title size |
| `windowOpacity` | 0 (opaque) | Opacity of every window, from 0 to 1 |
| `inactiveWindowAlpha` | 0 (off) | Opacity of windows that aren't in front |
| `windowBlur` | 0 (off) | When above 0, blurs what is behind windows |
| `toolbarExpandedHeight` | 28 | Toolbar height with icons only |
| `toolbarExpandedLabelHeight` | 42 | Toolbar height with labels |
| `toolbarPreferenceHeight` | 52 | Toolbar height in preference windows |
| `separatorWidth` | 1 | Width of separator lines |
| `pushButtonCornerRadius` | 6 | Push button corner radius |
| `defaultButtonPulsePeriod` | 2 | Seconds per pulse of the default button, when the theme has a `pushButton.default.pulse` part |
| `controlScale` | 0 (off) | Scales every bordered button, 1.2 is 20% bigger |
| `fontScale` | 0 (off) | Scales the system fonts |
| `menuRowHeight` | 0 | Smallest height of a menu row |
| `progressBarHeight` | 6 | Progress bar thickness |
| `colorWellInset` | 6 | Inset of the colour inside a themed colour well |
| `legacyScrollers` | 0 | 1 shows scroll bars all the time instead of overlay scrollers |
| `scrollerWidth` | 0 | Width of the always-shown scroll bars |
| `filePanelWidth`, `filePanelHeight` | 800, 448 | Size of the Open and Save panel |
| `filePanelCompactWidth` | 430 | Width of the small Save panel |
| `filePanelSidebarWidth` | 134 | Width of its sidebar |
| `filePanelSidebarRowHeight` | 28 | Height of a sidebar row |
| `filePanelToolbarHeight` | 62 | Height of its toolbar |
| `filePanelBottomBarHeight` | 60 | Height of its bottom bar |
| `filePanelColumnWidth` | 245 | Width of a column in column view |
| `filePanelColumnRowHeight` | 22 | Row height in column view |
| `filePanelListRowHeight` | 18 | Row height in list view |

### Colours

| Key | Default (light, dark) | What it colours |
| --- | --- | --- |
| `titleBar` | 0.886 grey, 0.22 grey | Title bars |
| `titleText` | 0.16 grey, 0.9 grey | Window titles |
| `titleTextInactive` | 0.6 grey, 0.54 grey | Titles of windows not in front |
| `separator` | 0.725 grey, 0.11 grey | Separator lines |
| `sheetBorder` | 0.725 grey, 0.11 grey | The edge of sheets |
| `accent` | the user's accent colour | Selected and default controls |
| `accentInactive` | 0.72 grey, 0.42 grey | The same in windows not in front |
| `sidebarBackground` | 0.965 grey, 0.17 grey | Sidebars, such as the one in the Open panel |
| `boxTitle` | label colour | Titles of boxes |
| `datePickerSelection` | light grey | The selected field in a date picker |
| `desktopLabel` | white | Icon names on the desktop |
| `toolTipBackground` | pale yellow | Tooltips |
| `toolTipText` | black | Tooltip text |

A theme may also set any system colour by its AppKit name, such as `windowBackgroundColor`,
`controlBackgroundColor`, `textBackgroundColor`, `textColor`, `labelColor`,
`secondaryLabelColor`, `controlTextColor`, `selectedTextBackgroundColor`,
`separatorColor`, `gridColor`, `linkColor` or `systemBlueColor`. Every app that asks
AppKit for that colour gets the theme's.

When the user has set `PDThemeAccentColor` in the global defaults, that colour string
replaces the theme's `accent`.

### Fonts

| Key | What it changes |
| --- | --- |
| `system` | The system font, used for most text in controls |
| `systemBold` | The bold system font |
| `menu` | Menu titles and menu items |
| `boxTitle` | Titles of boxes |

The value is a font's PostScript name, such as `Inter-Regular`. If the font isn't
installed, AppKit uses its usual font.

### Parts

Controls, drawn by AppKit:

| Part | States |
| --- | --- |
| `pushButton` | `default`, `pressed`, `inactive`, `disabled`, and `default.pressed` |
| `pushButton.default.pulse` | The glow that pulses on the default button |
| `checkBox` | `on`, `off` or `mixed`, each with `pressed`, `inactive` or `disabled` |
| `radioButton` | `on` or `off`, each with `pressed`, `inactive` or `disabled` |
| `popUpArrows`, `comboBoxArrow` | `inactive`, `disabled` |
| `textField` | none |
| `searchGlass` | `disabled` |
| `searchCancel` | none |
| `progressTrack` | none |
| `progressFill` | `indeterminate` |
| `sliderTrack`, `sliderFill` | `vertical`, with `inactive` or `disabled` |
| `sliderKnob` | `pressed`, `disabled` |
| `stepper` | `up`, `down`, `disabled` |
| `segmentTrack`, `segmentDivider` | none |
| `segmentSelected` | `inactive` |
| `box` | none |
| `focusRing` | none |
| `disclosure` | `open` or `closed`, with `disabled` |
| `helpButton` | `pressed` |
| `tableHeader` | `pressed` |
| `tableSelection` | `inactive` |
| `colorWell` | `active`, `disabled` |
| `datePicker` | `disabled` |
| `shadowlessSquareButton`, `circularButton`, `texturedSquareButton`, `smallSquareButton`, `texturedRoundedButton`, `roundRectButton`, `recessedButton`, `disclosureButton`, `inlineButton` | `on`, `pressed`, `inactive`, `disabled` |
| `scrollBarTrack` | `vertical` or `horizontal` |
| `scrollBarKnob` | `vertical` or `horizontal`, with `pressed` |
| `overlayScrollerTrack` | `vertical` or `horizontal` |
| `overlayScrollerKnob` | `vertical` or `horizontal`, with `light` |

Windows and menus:

| Part | States | What it is |
| --- | --- | --- |
| `titleBar` | `inactive` | The title bar |
| `windowClose`, `windowMinimize`, `windowZoom` | `hover`, `inactive`, `disabled` | The three window buttons |
| `sheet` | none | The background of a sheet |
| `menuBarBackground` | none | An app's own menu bar, when it draws one in its window |
| `menuBarItemSelected` | none | An open menu title in that bar |

The desktop apps:

| Part | App | What it is |
| --- | --- | --- |
| `systemMenuBarBackground` | menu bar | The bar along the top of the screen |
| `systemMenuBarItemSelected` | menu bar | An open menu title |
| `menuBarPanel` | menu bar | The panels of the status items, such as Wi-Fi and sound |
| `menuBarPanelSelection` | menu bar | The chosen row in those panels |
| `dockBackground` | Dock | The Dock's background |
| `dockIndicator` | Dock | The dot under a running app |
| `dockLabel` | Dock | The label shown over a tile |
| `finderToolbar` | Finder | The toolbar of a Finder window, with `inactive` |
| `sidebarSelection` | Finder | The chosen place in the sidebar |
| `finderIconSelection`, `finderLabelSelection` | Finder | A selected icon and its name in a window |
| `desktopIconSelection`, `desktopLabelSelection` | Finder | A selected icon and its name on the desktop |

`menuSelection`, `menuWindowBackground`, `pushButtonNormal`, `pushButtonPressed`,
`pushButtonHighlighted`, `scrollerTrack`, `scrollerKnob` and `tableViewHeader` are older
names. Only the shipped `Default.plist` sets them. Use the names above in new themes.

## Folder Themes

A folder theme is a folder `Default.theme` with:

* `Info.plist`: the theme, in the format above.
* `Images/`: PNG or TIFF pictures named after parts, such as `Images/pushButton.pressed.png`.
  A picture is used for a part the property list doesn't describe. The `insets` key at
  the top of the theme gives each part's left, right, top and bottom edges that don't
  stretch, by part name or by the part's first word. The `tile` key lists the parts that
  repeat instead of stretching.
* `Icons/`: PNG, TIFF or ICNS icons named after an image name, a bundle identifier such as
  `com.example.MyApp`, or one of `application`, `document`, `document-EXT` (for
  example `document-txt`) and `trash`. Finder, the Dock and other apps that ask AppKit for icons show these instead of
  the usual ones.
* `Fonts/`: font files, which the theme's apps can use by name in `fonts`.

In a folder theme, a colour may be `pattern` followed by a picture's path inside the
folder, such as `"pattern Images/linen.png"`, to fill with a repeating picture.

A folder theme may also name compiled code to draw parts (`codeBundle`, `rendererBundle`,
`renderer`). That's meant for developers and is beyond this page. Setting
`PD_THEME_NO_CODE=1` in an app's environment turns it off.

## Installing a Theme

Keep a copy of the shipped theme first, so you can go back:

```
sudo cp /System/Library/Themes/Default.plist /System/Library/Themes/Default.plist.orig
```

Check your theme before you install it. This prints `OK` when the file parses, and the
error with its line number when it doesn't:

```
python3 -I -c 'import plistlib,sys; plistlib.load(open(sys.argv[1],"rb")); print("OK")' MyTheme.plist
```

Then put it in place:

```
sudo cp MyTheme.plist /System/Library/Themes/Default.plist
```

Apps read the theme when they start, so the change shows in each app as it opens again.
Log out and back in to restart the menu bar, the Dock and Finder as well.

To go back to the shipped look, copy `Default.plist.orig` over `Default.plist` and log
out again. A system update replaces the file in `/System`, so keep your own copy
somewhere in your home folder.

To try a theme without changing the system, or as one user only, make a folder
`~/Library/Themes/Default.theme` and put the theme in it as `Info.plist`. It takes
precedence over the file in `/System`. Delete the folder to go back.

Light, Dark and the accent colour are still chosen in **Settings** > **Appearance**.
They work on top of the theme: a colour with `light` and `dark` values follows that
choice.

## An Example: Graphite

Graphite is a darker, flatter look with an orange accent. It makes the title bars dark
grey, gives windows and buttons smaller corners, shows scroll bars all the time, fades
windows that aren't in front a little, and gives the menu bar and the Dock dark
backgrounds.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<!-- Graphite: a dark, flatter take on the PD theme -->
	<key>metrics</key>
	<dict>
		<key>windowCornerRadius</key>
		<real>6</real>
		<key>sheetCornerRadius</key>
		<real>6</real>
		<key>pushButtonCornerRadius</key>
		<real>4</real>
		<key>windowTitleBarHeight</key>
		<real>26</real>
		<key>legacyScrollers</key>
		<integer>1</integer>
		<key>scrollerWidth</key>
		<real>12</real>
		<key>inactiveWindowAlpha</key>
		<real>0.92</real>
	</dict>
	<key>colors</key>
	<dict>
		<key>titleBar</key>
		<dict>
			<key>light</key>
			<string>0.30 0.31 0.33</string>
			<key>dark</key>
			<string>0.16 0.17 0.18</string>
		</dict>
		<key>titleText</key>
		<string>0.95 0.95 0.95</string>
		<key>titleTextInactive</key>
		<string>0.62 0.62 0.62</string>
		<key>accent</key>
		<string>0.95 0.55 0.20</string>
		<key>sidebarBackground</key>
		<string>0.20 0.21 0.22</string>
		<key>toolTipBackground</key>
		<string>0.15 0.15 0.16 0.95</string>
		<key>toolTipText</key>
		<string>0.95 0.95 0.95</string>
		<key>windowBackgroundColor</key>
		<string>0.22 0.23 0.24</string>
		<key>controlBackgroundColor</key>
		<string>0.18 0.19 0.20</string>
		<key>textBackgroundColor</key>
		<string>0.16 0.17 0.18</string>
		<key>textColor</key>
		<string>0.93 0.93 0.93</string>
		<key>labelColor</key>
		<string>0.93 0.93 0.93</string>
		<key>controlTextColor</key>
		<string>0.93 0.93 0.93</string>
	</dict>
	<key>fonts</key>
	<dict>
		<key>menu</key>
		<string>Inter-Regular</string>
	</dict>
	<key>systemMenuBarBackground</key>
	<dict>
		<key>type</key>
		<string>fill</string>
		<key>color</key>
		<string>0.12 0.12 0.13 0.92</string>
	</dict>
	<key>dockBackground</key>
	<dict>
		<key>type</key>
		<string>fill</string>
		<key>color</key>
		<string>0.12 0.12 0.13 0.85</string>
		<key>border</key>
		<string>1 1 1 0.15</string>
		<key>radius</key>
		<real>14</real>
	</dict>
	<key>effects</key>
	<dict>
		<key>tableSelection</key>
		<dict>
			<key>fill</key>
			<string>@accent</string>
			<key>radius</key>
			<real>4</real>
		</dict>
		<key>pushButton</key>
		<dict>
			<key>gradient</key>
			<dict>
				<key>colors</key>
				<array>
					<string>0.36 0.37 0.39</string>
					<string>0.28 0.29 0.31</string>
				</array>
			</dict>
			<key>border</key>
			<dict>
				<key>color</key>
				<string>0 0 0 0.5</string>
			</dict>
			<key>radius</key>
			<real>4</real>
		</dict>
		<key>pushButton.pressed</key>
		<dict>
			<key>fill</key>
			<string>0.20 0.21 0.22</string>
			<key>border</key>
			<dict>
				<key>color</key>
				<string>0 0 0 0.5</string>
			</dict>
			<key>radius</key>
			<real>4</real>
		</dict>
		<key>pushButton.default</key>
		<dict>
			<key>fill</key>
			<string>@accent</string>
			<key>radius</key>
			<real>4</real>
		</dict>
	</dict>
</dict>
</plist>
```

Save it as `Graphite.plist`, check it as shown above, and install it
as described above.

Some apps draw parts of their windows with their own fixed colours, Settings among them,
so a dark theme leaves light patches in those apps.

## Writing a Theme

* Start small. Set a few colours and metrics, install, log out and look, then add more.
  Everything you leave out keeps its usual look.
* Any text editor works. Keep the file valid XML and run the check above after
  each change. A file that doesn't parse is ignored as a whole, and the built-in look is used.
* To find the right numbers for a colour, divide each 0 to 255 value by 255. `#3A7BD5`
  is `"0.227 0.482 0.835"`.
* A language model can write a theme for you. Give it this page, the look you want, and
  ask for a complete property list using only the keys listed here. Check what comes
  back with the check above, and look out for made-up keys: AppKit ignores any key it
  doesn't know, so a wrong key does nothing rather than failing.
* Give a part a `.dark` version when it should look different in dark mode, such as
  `dockBackground.dark`.

## Known Limits

* There's no way to choose between themes. The one in use is always the one named
  `Default`. AppKit also reads a `PDTheme` user default and a `PUREDARWIN_THEME`
  environment variable naming a theme, but nothing in the system sets them, and they
  aren't a supported way to switch yet.
* There's no theme setting in Settings, and no tool to reload a theme in running apps.
  Apps take a new theme when they start.
* Window frames drawn by the compositor for apps that don't use AppKit, such as Wayland
  and X11 apps, aren't themed. They follow only Light or Dark. The **Rounded window
  corners** and **Window shadows** switches in Settings are separate from the theme.
* The wallpaper isn't part of a theme. It is chosen in **Settings** > **Desktop &
  Wallpaper**, or with the `wallpaper` command.
* Only the parts listed on this page are themeable. Menus, text views, tab views and
  many other controls keep their usual drawing.
* Apps that draw with their own fixed colours, instead of AppKit's system colours,
  ignore the theme's colours.
* The `title` font role, mentioned in the AppKit headers, isn't read anywhere yet. Window
  titles use the system font.
