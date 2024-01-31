# What is a Colour String?
In ChatColor, many of the features use Colour Strings to represent a player's colour. This page will help you understand the different types of Colour Strings and how to write them correctly.

Colour Strings use a combination of the `&` symbol, colour identifiers such as `a`, `4`, and `%red-gradient`, and modifier identifiers such as `l`, `m`, and `k`.

They are used in just about every command and config file **except** from when you are setting someone's colour, which uses a different approach. See the **Main Command Usage** page (coming soon) for more information on that.

# Types of Colours
The five types of colours in ChatColor are as follows:
* Legacy Colours (`0`, `1`, `a`, `b`, etc.)
* Hex Colours (`#123abc`, `#38f2c2`, etc.)
* Rainbow Colours (`u[a,b,c]`, `u[#123456,#abcdef]`, `u[a,#123456,4,#abcdef]`, etc.)
* Gradient Colours (`g[a,b,c]`, `g[#123456,#abcdef]`, `g[a,#123456,4,#abcdef]`, etc.)
* Custom Colours (`%red-gradient`, `%bright-rainbow`, etc.)

**Informational Links:**<br>
[Legacy Colour & Modifier Codes](https://htmlcolorcodes.com/minecraft-color-codes/)<br>
[Hex Colour Picker](https://www.google.com/search?q=hex+colour+picker)<br>
[Custom Colours Info](https://github.com/MCSulphate/ChatColor2/wiki/Custom-Colours)

# Writing Colour Strings
Using the information above about colours, you can write Colour Strings by combining exactly **one** colour with the `&` symbol, and then any number of modifiers all with a `&` symbol before them, with no spaces.

**Examples**<br>
`&a&l&n` - Bright green, bold, and underlined<br>
`&#00ff00&l` - Green and bold (hex version)<br>
`&u[a,b,c,d]` - A rainbow of bright green, aqua, bright red, and magenta.
