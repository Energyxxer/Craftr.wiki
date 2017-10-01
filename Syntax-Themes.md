Syntax themes are a way to customize the look and feel of Craftr. However, these can't be selected independently from the GUI theme, as they are meant to be chosen by the GUI theme designer.

The way a syntax theme works is by giving every token type out of a file its own format.
A token is an individual segment of an overall file that has meaning. For example, `1` is a number literal token. `hours` is an identifier token. `"Hello World"` is a string literal token. `public` is a keyword token (in Craftr, not in JSON).
A syntax theme gives these tokens their own look based on type and attributes.

A typical syntax theme property key follows this format:

    <token type>.[foreground, background, bold, italic] = <value>

The token type would be in lowercase. The second part specifies what kind of property one would like to modify:
1. `foreground` (Color) changes the color of the text.
2. `background` (Color) changes the color behind the text.
3. `bold` (Boolean) whether the text should be bold.
4. `italic` (Italic) whether the text should be italic.
These properties can coexist in the same property file.

Example:

    comment.foreground = #666
    comment.italic = true

Specifies that a comment should be both gray and italic.

There is a special kind of property for syntax themes. Often will you find a token that has a concrete meaning, but you want it or certain parts of it to appear special to the user. This is where you'll need to use attributes. These follow the same format as normal tokens would, except the token type would be replaced by the attribute name, and the key would be preceded by a tilde (`~`). These will override the styles specified in the corresponding token type.

Example:

    ~is_entity.foreground = #9F7

`is_entity` specifies that the token represents an entity, albeit being treated as an identifier internally by the compiler. However, one would usually want to see these with a different color to let the user know that this is a default entity.

Another special, more advanced property for syntax themes is a parser property (which is exclusive to Craftr files). These are more context-dependent and can format certain tokens based on where in a Craftr file it is. For example, if you would like all field names to be a different color, you could use the following:

    $unit_component.variable.inner.variable_declaration_list.variable_declaration.variable_name.foreground = #9876aa

Meaning that inside a `unit_component` (structure for methods and variables), then inside `variable` (a variable), then inside `inner`, then inside `variable_declaration_list` (the list of variable name/value pairs), inside `variable_declaration` (one name/value pair), the token with name `variable_name` will be styled with a purple color.
This type of property is very advanced, and requires an understanding of how the parser functions. If you'd like to see the full structure of a Craftr file, you can take a look at the declaration for all the language productions [in this class](https://github.com/Energyxxer/Craftr/blob/master/craftr-lang/src/main/java/com/energyxxer/craftrlang/compiler/parsing/CraftrProductions.java).

Following is a list of supported languages with both their token types and token attributes:

# Craftr Syntax

## Token types:

1. **null**: A token representing a `null` value. (null)
2. **modifier**: A keyword that modifies the unit/field/method in question. (public, static, compilation...)
3. **unit_type**: A keyword that represents an unit type. (entity, item, class, feature, enum)
4. **unit_action**: A keyword that introduces an action for the unit. (extends, implements, requires)
5. **brace**: A parenthesis, curly brace or square brace. (`(`, `)`, `{`, `}`, `[`, `]`)
6. **data_type**: A keyword that represents a native data type. (int, String, float, boolean, void, char)
7. **operator**: A symbol representing an operator. (+, -, *, /, %, =, <, <=, >, >=...)
8. **identifier_operator**: An unary operator added before or after an identifier to increment or decrement its value. (++, --)
9. **logical_negation_operator**: Unary operator that negates a boolean value. (!)
10. **keyword**: A general keyword. (if, else, while, break, continue, return...)
11. **comment**: A single-line or multi-line comment. (`//Just a regular comment`...)
12. **dot**: A dot. (.)
13. **comma**: A comma. (,)
14. **colon**: A colon. (:)
15. **lambda_arrow**: A lambda arrow. (->)
16. **number**: An integer or floating point number. (5, 5.0...)
17. **string_literal**: A string literal with any delimiter. (`"Hello World!"`...)
18. **annotation_marker**: The header of an annotation (@)
19. **blockstate**: A blockstate (Block.LOG **#axis=y**...)
20. **boolean**: A boolean value (true, false)
21. **identifier**: An identifier is defined as any token that doesn't match any of the other token types. In some languages (such as JSON), it's safe to assume an identifier is an error. That, however, isn't the case for Craftr.
22. **end_of_statement**: A semicolon ending a statement (;)

## Token Attributes:

1. **~is_pseudo_keyword**: An identifier that should appear like a keyword. (this)
2. **~is_entity**: An identifier that matches the ID of a vanilla Minecraft entity. (armor_stand, area_effect_cloud, sheep...)
3. **~is_enum**: Marks an identifier that refers to a native enum. (Block, Dimension, Gamemode, Particle...)
4. **~is_enum_value**: Marks an identifier that refers to the value of a native enum. (Block.**STONE**, Dimension.**END**...)
5. **~is_annotation**: Refers to multiple identifiers that make up an annotation. (`@Promise("static")`)
6. **~string_literal.escape**: Refers to escaped characters within a string literal. ("C: **\ \** Desktop") (I couldn't get this one to format properly, sorry)


---


# JSON Syntax

## Token types:

1. **string_literal**: A string literal. (`"Hello World!"`...)
2. **number**: An integer or floating point number. (5, 5.0...)
3. **boolean**: A boolean value (true, false)
4. **brace**: A curly brace or square brace. (`{`, `}`, `[`, `]`)
5. **comma**: A comma. (,)
6. **colon**: A colon. (:)
7. **identifier**: An identifier is defined as any token that doesn't match any of the other token types. In some languages (such as JSON), it's safe to assume an identifier is an error, and can be formatted as such.

## Token attributes:

1. **~is_property**: Marks a string literal that represents the name of an object property; that is, it's followed by a colon. ("display", "rotation"...)
2. **~string_literal.escape**: Refers to escaped characters within a string literal. ("C: **\ \** Desktop") (I couldn't get this one to format properly, sorry)