Thanks for your will to contribute to Epherome!

This article is for introducing what the basic workflow of Epherome is.

## Basic Workflow

- Fork this repository and clone it.

- Write code and(or) do your changes.

- Run check scripts to ensure your changes is compliant:
  ```shell
    npm run lint
  ```
  This command will do an ESLint check, TypeScript check, Rust Cargo check, prettify your code, and so on...
- Add your changes to git

  Basically `git add .`
- Commit your changes to git

  Basically `git commit `

  Please follow the [commit message guide](#commit-message-guide)
- Push your changes to your repository
- Send a pull request

## Commit Message Guide
A basic commit message should be `type(scope): description`.

a `type` including:
- feat: New features 🚀
- fix: Fix some scary bugs 😨
- docs: Update documents 📃
- style: Code style optimizations 🌹
- refactor: Just rewrite something. No new feature, no bug fixes. 🍺
- perf: Performance optimizations ✈️
- test: Add or edit test suites ⏳
- chore: Toolchain changes 🥱
- revert: Revert some changes 💔
- lang: Add new language support 🎉

`scope` is what the commit affects. Usually filename, pathname, or feature name. If the commit is too global to describe its scope, use `*`.

Of course, `scope` is optional. It's allowed to ignore it ~~(Btw ResetPower always ignores it)~~

`description` is the easiest part! You can describe the commit in your own way, with emoji is better!

> If you still don't understand very much, try reading the commit history plz~