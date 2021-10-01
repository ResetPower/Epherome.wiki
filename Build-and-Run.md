How to build and run Epherome from source code? You may be very confused, right?

I'll show you some basic commands for it!

## Quickstart

First, you need to install the following on your computer:
- Node.js 14
- Node Package Manager (npm) 7
- Rustup Toolchain (Including `rustc` and `cargo`)

> When you install Node.js, npm 6 will be installed as well.
>
> You'd better upgrade your npm to 7 by running
> `npm install -g npm@7.23.0`
>
> *Note that 7.23.0 is the latest npm version when I wrote this article, you'd better see the current latest version on [npm official site](https://npmjs.com/package/npm)*

Epherome project includes two package managers:
`npm` and `cargo`.

I won't introduce them anymore because I trust that you've learned them, right?

Ensure that your network connection is normal, then run
```shell
npm install # Install npm dependencies
cargo build # Install cargo dependencies
```

Wait a minute patiently, dependencies will be downloaded on your computer successfully!

## Run 🍺

I know you can't wait. Just run
```shell
npm run dev
```
If you don't see an npm error and the process exited, you may be successful.

Wait for several seconds and a window will appear! THIS IS EPHEROME!!!

> Wait, what, you see an npm error? Oh my god, that's too bad! See [FAQ](#frequently-asked-questions)!
>
> Still can't solve the problem? [Issue](/ResetPower/Epherome/issues/new) it!

OK, I will introduce some common scripts:
- `npm test`: Run Test
- `npm run dev`: You've known it.
- `npm run prod`: Build production-ready code to `dist` folder.
- `npm run eslint`: As the name suggests, it runs eslint to check your JavaScript/TypeScript code!
- `npm run prettier`: As the name suggests, it runs prettier to prettify your JavaScript/TypeScript code!
- `npm run package`: I think you don't need it. It's for building Epherome production. It's commonly invoked by GitHub Actions.

## Build 📀
Want to build productions to test? Here's some notice:
- Use different version names (Modify version name in `package.json`)

  For example, the former version name is `3.2.6`, modify it to `3.2.6-edition.123456`
  > You must follow the [semver](https://semver.org/)
  >
  > This is for avoiding mixing up 😨
- Don't distribute the production, please!!! If you must, fork this repository, make your edition open source

OK Let's start! 📀

Just run
```shell
npm run prod
npm run package
```

It may take a lot of time... Be patient plz~

Then find your executable in `package` folder!

## Frequently Asked Question
solution of some frequent problems...

**It shows `Error: spawn path/to/esbuild.exe ENOENT`**

Upgrade your npm to 7 and rerun `npm install`

If it still not works, run `node ./node_modules/esbuild/install.js`

**Others**

Please [Issue](/ResetPower/Epherome/issues/new) it!