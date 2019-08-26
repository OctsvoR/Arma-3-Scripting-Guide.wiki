# Text Formatting

If we want to show non-string value while executing `hint` command, we can't just type like `hint 100`, hint wants the value to be a string. We would need to pass in the `format` command into the `hint` command.

The syntax of the `format` command is really simple:

`format [formatString, var1, var2 ...]`

Here's the explanation of what those parameters are:

- `formatString` is a string that contains text and/or references to the next passed parameters. The references are written as `%1`, `%2`, and so on.
- `var1` is a variable referenced by `%1`.
- `var2` is a variable referenced by `%2`, and so on.

## Implementation

Let's try to implement text formatting by passing it into the `hint` command.

`hint format ["Money: %1", 100]`

If we try to execute that, we get this result:

x

By the result above, we can see that the hint shows a message that says "Money: 100".

Let's try another example:

`hint format ["Health: %1, Ammo: %2", 100, 30]`

If we try to execute that, we get this result:

x

By the result above, we can see that the hint shows a message that says "Health: 100, Ammo: 30".

So, by those given examples, we can conclude that `%1` refers to the 2nd parameter, `%2` refers to the 3rd parameter, and so on.

The implementation of the `format` command isn't always applied for the `hint` command. It can be implemented into any command that needs to pass a string data type in.