# Variables

Variables allow us to **store data temporarily** that can be accessed or changed later. 

## Declaration

A variable consists of **identifier**, **operator**, and **value**. 
- **Identifier** is the variable name, which can be mentioned to access the value, 
- **Operator** is what are we going to do with the variable, 
- **Value** is the value of the stored data in the variable.

By what a variable consists of, declaration of variables consist of those components too. Let's see the example below:

`money = 100`

> That example can be interpreted as: "Declare a variable called money with the value of 100".

In that example, we can see that it consists of 3 components: **identifier**, **operator**, and **value**. `money` is the identifier, `=` is the operator, and `100` is the value.

## Accessing/Getting

Accessing the value of a variable can be done by mentioning the identifier. Let's see the example below:

`hint format ["%1", money]`

> That example can be interpreted as: "Show hint that tells the value of the money variable".

In that example, we can see that the money variable is accessed by the `format` command to get its value. In order to prove it, let's try to execute the example below:

```
money = 100;
hint format ["%1", money];
```

When we try to execute that block of code, we get this result:

x

By the result above, we can see that the hint tells the value of the money variable, which is 100.

## Changing/Setting

We can set the value of a variable in two ways. By setting it directly, or increase, decrease, multiply, and divide the value.

- Direct setting: The value of the variable is set as the given value.
- Non-direct setting: The value of the variable is either increased, decreased, multiplied, or divided as much as the value given.