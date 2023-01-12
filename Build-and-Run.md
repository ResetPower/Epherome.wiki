This article shows how to build and run Epherome from source code.

## Quickstart

To get started, you need to install the latest Node.js and NPM.

Ensure that your network connection is normal, then run
```shell
npm install # Install npm dependencies
```

Wait a minute patiently, dependencies will be downloaded on your computer successfully!

## Run 🍺

I know you can't wait. Just run
```shell
npm start
```
If you don't see an npm error and the process exited, you may be successful.

Wait for several seconds and a window will appear! THIS IS EPHEROME!!!

> Wait, what, you see an npm error? Oh my god, that's too bad! [Issue](/ResetPower/Epherome/issues/new) it!

OK, I will introduce some common scripts:
- `npm start`: You've known it.
- `npm run prod`: Build production-ready code to `dist` folder.
- `npm run lint`: As the name suggests, it runs linters to check your JavaScript/TypeScript code!
- `npm run prettier`: As the name suggests, it runs prettier to prettify your JavaScript/TypeScript code!
- `npm run make`: I think you don't need it. It's for building Epherome production. It's commonly invoked by GitHub Actions.

## Build 📀
Want to build productions to test? Here's some notice:
- Use different version names (Modify version name in `package.json`)

  For example, the former version name is `3.2.6`, modify it to `3.2.6-edition.1145141919810`
  > You must follow the [semver](https://semver.org/)
  >
  > This is for avoiding mixing up 😨
- Don't distribute the production, please!!! If you must, fork this repository, make your edition open source adhering to the license.

Let's start! 📀

Just run
```shell
npm run prod
npm run make
```

It may take a lot of time... Be patient plz~

Then find your executable in `package` folder!