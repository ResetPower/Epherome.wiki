This article is in order to tell you how to contribute translations to Epherome.

Thanks to all the nice contributors, including you, the reader of this clumsy article.

## Basic Knowledge Requirements

- TypeScript React (very basic so that you can make your first step)
- Git

## 📙 In UI Code

UI code are everywhere in the source code, not exactly, most of them are in the folder `/src/eph/views`.

You just find the position in the code of the text you are going to internationalize.

For a simple example, you are going to internationalize the `New Player` text in the server control page.

> This is _de facto_ a too bad example. But I won't tell you why.

Imagine the UI code is a lovely tiny cat, she is lying in the `/src/eph/views/ServerControlPage.tsx`, we just open it, and then we can see... 
~~a huge piece of shit mountain, how can a lovely cat sleep here!!!~~ so many codes...

Then we find and find, find and find, then we sought

```tsx
<div
  onClick={() => setCreating(true)}
  className={`rcs-hover flex items-center select-none cursor-pointer font-medium p-3 mb-3 ${
    creating && "rcs-hover-active"
  }`}
>
  <MdAdd /> New Server
</div>
```

She is the lovely cat we are always finding!

Then we just

```diff
- <MdAdd /> New Server
+ <MdAdd /> {t("newServer")}
```

Till here, you did a very good job! The TypeScript compiler may think it is wrong. Who cares! Just go to the next step and it will be seen correct by the compiler.

> To import the `t` function if this file didn't, add `import { t } from "eph/intl";` to the top of the file.

## 📙 In Definition File

### Add a Definition in English

Go to `/src/eph/intl/en-us.ts`

Then add a line to the variable `enUs.definition`, for example, we

```diff
const enUs = {
  name: "en-us",
  nativeName: "English",
  definition: {
    ...
    "otherKey": "Other Text"
+   "newServer": "New Server"
    "otherKey": "Other Text"
    ...
  }
}
```

Just put the original text to the right and the key named with camelCase to the left.

### Add a Definition in Your Target Language of Internationalization

> If you want to translate Simpified Chinese text, it is recommended to read [The Chinese Copywriting Guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines)

Find the language you are going to internationalize in the `src/eph/intl` folder, if there's not, start a new file.

Then we do the same thing again, for example, in `src/eph/intl/la-lg.ts`

> `la-lg` is not a valid language. I'm just giving a too bad _ad hoc_ example.

```tsx
const laLg = {
  name: "la-lg",
  nativeName: "μπλαμπλα", // the name of the language in the language
  definition: {
    ...
    "otherKey": "μπλαμπλα"
    "yourKey": "το κείμενο σου"
    "otherKey": "μπλαμπλα"
    ...
  }
}
```

## 🛠 Deal with Templates!

Do you know what does `{0}` mean in the language definition files?

They mean to use the zeroth text received from function `t`.

For example, in UI code, we `t("someKey", "someText")` where in the definition there is `"someKey": "1 + 1 = {0}"`, it will show `1 + 1 = someText` in the UI.

### 🔗 What about a Link?

If you need to insert a link into the internationalized text, use a new kind of `t` function, which is `tLink`.

Usage

```diff
-t("someKey", /*...???... whatShouldIdo*/);
+tLink("someKey", "https://epherome.com", "Our Official Site"); // ✅ This is only an example. The third argument can be omitted.
```

> This function is lying in `eph/intl` too.

### 😱 Restrictions of `tLink`

Function `tLink` only supports one argument, which can be represented as `{0}`.

For more detailed information, see directly the definition of the function.

## ⛰️ In IntlStore

If you created a new language. You should register it in the `/src/eph/intl/index.ts`.
Otherwise, you **don't need to do that, please skip over this chapter**.

```diff
+import laLg from "./la-lg";

...codes...

// the only instance of IntlStore
export const intlStore = new IntlStore(
- [enUs, jaJp, zhCn, ruRu],
+ [enUs, jaJp, zhCn, ruRu, laLg],
  configStore.language
);

...codes...
```

Then you successfully created a new language available for Epherome!

## ❌ Attention

Prettify your code before committing, use `npm run prettier`, or if your editor has a corresponding Prettier plugin which is set up to auto prettify your code, that's very good.

## 🚀 Pull Request!

### Commit Message

Your commit message should obey the following pattern: `lang(la-lg): <action>`

Change `la-lg` to the language code of your target language of internationalization.

The **actions** including the following:
- 📓 create: used when you created a file for a new language.
- 🔧 edit: used when you corrected the mistakes of the current language definition.
- 📙 complete: used when you increased some items to the current incomplete language definition.

For example, if you created the language Greek, you say `lang(el-gr): create`,
if you added some items to the incomplete Simplified Chinese language definition, you say `lang(zh-cn): complete`,

### Other Rules

- You need to merge all your changes into one commit. Unless you have contributed more than one language.
- When your changes are not approved by the maintainer, use `git reset HEAD^` to back to the last commit and edit your contents adhere to the comments of the maintainer, then add `-f` to your `git push` command, it will prevent the number of new commits from increasing.

Then wait for your approval.