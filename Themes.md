Themes are a customization tool for Craftr's look and feel. These consist of .properties files within the Craftr resources directory.
There are two types of themes for Craftr: 
* **GUI Themes**: This is what one usually thinks of when someone says "Theme". This customizes the look and feel of the program's interface. It can modify window component colors, font, component size, etc. Within the Craftr directory, they are stored in `/resources/themes/gui`.
* **Syntax themes**: This is the second type of theme. This customizes the color and format of the syntax highlighter for different languages. At the moment there is support for Craftr Syntax and JSON Syntax. Within the Craftr directory, they are stored in `/resources/themes/syntax`.

This is a (WIP) comprehensive guide on how to write your own themes:

# Switching GUI themes
To choose a theme within Craftr, you must do the following:
1. Go to Window > Settings
2. Select the Appearance section
3. Press the button under "GUI Theme". It should display a list of available GUI themes. Select the theme you want to enable.
4. Press OK.

# Creating a theme file
To create a file for a theme of any type, its extension should be .properties, and it should be located in the appropriate directory within the main Craftr directory. The Craftr directory is located at the user home, usually at `C:\\Users\[COMPUTER NAME]\Craftr`. Inside this folder, create a new `resources` folder (if it doesn't already exist).

Inside this `resources` folder, create a new folder called `gui` (or `syntax` if you're willing to add a syntax theme instead), and place your .properties file inside that newly created folder. If you've done it correctly, go to Craftr select your theme in the settings.

If you make changes to your theme while Craftr is open, simply press Ctrl+T to refresh the theme without having to deselect and select in the settings dialog.

# Theme properties syntax
A typical line in a .properties file is made up of the following structure:
`<key> = <value>`
The left hand side, or the key, is the string property the line is assigning the value to.

Values, however, aren't just strings, as they usually are in other systems that use .properties files. For Craftr themes, values can be one of the following types:
1. **Color**: A value can represent a color. This is what you'll be using the most. Color values come in two notations: hex notation and rgb notation. A hex color may be of the following formats:
* `#XXX`
* `#XXXXXX`

The rgb notation may follow the following formats:
* `rgb(R, G, B)` where R, G and B are red, green and blue values, respectively, in a [0,255] range, inclusive.
* `rgb(R, G, B, A)` where R, G, B and A are red, green, blue and alpha values, respectively. RGB values are specified in a [0,255] range, inclusive, whereas the alpha value is specified in a [0,1] range, inclusive.

2. **Boolean**: A value can represent either `true` or `false`.
3. **Integer**: A value can represent an integer number. For this, just write the number. No fancy notation.
4. **Float**: A value can represent a floating point number. For this, just write the number. No fancy notation either.
5. **Reference**: A value can also reference another. To reference another property, type `@`, followed by the key of the property.
6. **String**: The default type. If the value doesn't represent any of the previous types, it will default to a string.

Lines can also be commented using a hash symbol (`#`).

Here is an example using comments and all the types:

    # Hex color:
    number.foreground = #6897BB
    # rgb color:
    General.foreground = rgb( 187, 187, 187 )
    # rgba color:
    ImageViewer.crosshair = rgb( 255, 255, 255, 0.25 )
    # Boolean:
    comment.italic = true
    # Integer:
    Explorer.item.height = 25
    # Float:
    Tooltip.opacity = 0.5
    # Reference:
    Explorer.icon.foreground = @General.foreground
    # String:
    Explorer.item.selectionStyle = LINE_LEFT
