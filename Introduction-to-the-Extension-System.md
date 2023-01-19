Welcome to the new feature of Epherome, the extension system!

This is a useless feature now. But who cares!

From learning this, you will have a lot of fun with developing some humorous Epheromium extensions.

> **Epheromium** is the *ad hoc* adjective form for Epherome.

## 🥰 Getting Started

Epheromium extension is, *de facto*, and *prima facie*, a very weird thing. You just write some JSON files and that works.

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

> You will ask, what about other features?
> Well... This is the only... 😭