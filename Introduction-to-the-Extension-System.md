Welcome to the new feature of Epherome, the extension system!

This is a useless feature now. But who cares!

From learning this, you will have a lot of fun with developing some humorous Epheromium extensions.

> **Epheromium** is the *ad hoc* adjective form for Epherome.
>
> JSON 5 is now available in extension development.
>
> This article describes the feature of the extension system after Epherome 0.7.3.

# 🥰 Getting Started

Epheromium extension is, *de facto*, and *prima facie*, a very weird thing. You just write some JSON files and that works.

However, support for other programming languages is on the way.

In the several next versions of the extension systems, maybe I will add some new features to them, such as invoking JavaScript code or something else. But now, it is a weird system, just worked on simple JSON files.

> Some people will say, such a weird extension system is not weird *per se*, but for such a weird Epherome it is really a *quid pro quo*!

You create a new folder, name it `hello-eph` or something else you like, and enter it, and create a `manifest.json`, then add
```json
{
  "name": "whatever-you-like",
  "version": "0.0.0", /* this is not important */,
  "entry": "src/index.js" /* this is important */
}
```

Then, you just as the file wrote, create a folder `src` and put a file `index.json` in it, and add
```json
{
  "invoke": "NotificationManager",
  "action": "put",
  "arg": {
    "type": "info",
    "message": "Hi~"
  }
}
```

You import it to your Epherome, then reload, you will see a bizarre notification in your Epherome.

<img width="341" alt="image" src="https://user-images.githubusercontent.com/49084517/213359146-22a265f6-2e40-4896-8fdd-dd1349fcf933.png">

# 🏗️ Elements of JSON code

## 📃 File

A **file** is a file with the extension `.json`. It may be weird, but a file is just like a source file for Epheromium extensions.

This file can contain a json object or a json array, which is a solo command and multiple commands. The *command* will be introduced in the next section.

Just like what you do in some programming languages, you mark a command defining a variable or function *public* so that it is made accessible for other files.

## 🥵 Command

A command is a line of code. You can define a function or a variable, import structures from other files, invoke functions or something. The standard library of Epherome (ESL, Epheromium Standard Library) is always available in every context, so there is no need to import them. If you would like to define a structure whose name conflicted with the ESL, which may cause horrible things, you'd better not do that.

Names for structures are *de jure* unlimited, however, you'd better use ASCII characters, in avoiding of strange encoding problems.

### define

Define a structure. Such commands must have a key `define`. You write decorators split by space, then comes the type of the structure, last comes the name of your structure.

> Spaces are **NOT ALLOWED** in names of structures.

For example
```json5
[
  {
    "define": "public mut var i",
    "value": 3
  },
  {
    "define": "public fn main",
    "body": [] /* an array or an object, which is a solo command or multiple commands. */
  }
]
```

### invoke

Invoke a function.

For example
```json

```

> To be continued.

### assign

### import

## 🍺 List of decorators, structures and types

### Decorators

- `public`: Being accessible for external code.
- `mut`: Being mutable by the assign action. Variables are immutable by default.

### Structures

- Function: Defined by the keyword `fn`.
- Variable: Defined by the keyword `var`.

### Types

- number
- string