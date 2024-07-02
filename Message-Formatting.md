# Tokens

Several properties of a collection support custom messages to be sent to players, which support special formatting tokens. These are:

- `{p}`: Player display name
- `{d}`: Collection display name
- `{n}`: Internal collection name
- `{c}`: Number of objects the player has found from the collection
- `{t}`: Total number of objects from the collection
- `{p}`: The percentage of objects found from the collection

Any instance of these tokens will be replaced with the corresponding value.

# Colors

Colors are also supported using the ampersand (`&`) followed by the color code. If you've used Essentials, it's the same system. [Here's a good reference](https://www.digminecraft.com/lists/color_list_pc.php).

# Examples

Token values:
- `{p}`: Bob123
- `{d}`: Koroks
- `{n}`: koroks
- `{c}`: 6
- `{t}`: 29
- `{p}`: 20.7%

Legend: `format` -> formatted message

- `You've found something! ({c}/{t})` -> You've found something! (6/11)
- `You've found something! ({c}/{t}, {p})` -> You've found something! (6/11, 20.7%)
- `Congratulations {p}, you've found all {d}!` -> Congratulations Bob123, you've found all Koroks!