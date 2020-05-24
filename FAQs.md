### Table of Contents

* [What can I use as a "path"?](#what-can-i-use-as-a-path)
* [Where is the settings file saved?](#where-is-the-settings-file-saved)
    * [Can I change this?](#can-i-change-this)
* [Can I use Electron Settings in both the main and renderer processes?](#can-i-use-electron-settings-in-both-the-main-and-renderer-processes)
* [What data types may be stored?](#what-data-types-may-be-stored)
* [Do I need to wait for `app.whenReady()`?](#do-i-need-to-wait-for-appwhenready)


<hr/>
<br/>


### What can I use as a "path"?

When reading or writing settings, the "path" is simply the location of the property to get or set. For the most part, paths are the string equivalent of [dot notation](http://www.dev-archive.net/articles/js-dot-notation/) in JavaScript, but a path may also be an array of strings, or even contain array syntax, such as `[0]`. This works because Electron Settings uses [`lodash.get()`](https://lodash.com/docs/4.17.15#get) behind the scenes. Take a look at the following examples.

Given:

```json
{
  "color": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

```ts
await settings.get('color.name');
// => "cerulean"

const n = 'name';
await settings.get(['color', n]);
// => "cerulean"

await settings.get('color.code.rgb[1]');
// => 179
```

With this level of versatility, you do not just have to set top-level keys like you would have to with LocalStorage, you can deeply nest properties like any other object in JavaScript.

<hr/>

[Back to Top]


<br/>
<br/>


### Where is the settings file saved?

In general, the settings file is stored in your app's [user data directory](http://electron.atom.io/docs/api/app/#appgetpathname) in a file called `Settings`. The default user data directory for your system can be found below.

* **MacOS**

    If you're running macOS, your app's default user data directory is `~/Library/Application\ Support/<Your App>`.

* **Windows**

    If you're running Windows, your app's default user data directory is `%APPDATA%/<Your App>`.

* **Linux**

    If you're running Linux, your app's default user data directory is either `$XDG_CONFIG_HOME/<Your App>` or `~/.config/<Your App>`.


#### Can I change this?

If you wish, you may change the name or location of the settings file using [`configure()`](https://github.com/nathanbuchar/electron-settings/wiki/API-Documentation-%28v4%29#configure). Just note: This should be done cautiously, as it may have unintended consequences. In general, the path to the settings file should only be used for debug purposes, and _not_ in production apps.

Alternatively, you may change your app's default user data directory by calling Electron's [`app.setPath()`](https://electron.atom.io/docs/api/app/#appsetpathname-path) method before the `ready` event of the `app` module is emitted, but this is **not recommended**, as it will likely cause unintended consequences.

<hr/>

[Back to Top]


<br/>
<br/>


### Can I use Electron Settings in both the main and renderer processes?

**Cautiously.** Electron runs in multiple different processes: one main process, and a renderer process for each browser window. The memory and resources for each process are isolated from each other, meaning they possess their own unique instances of each module—including Electron Settings. Because of this, it's possible for the any of the Electron Settings instances to access the settings file at the same time and collide, resulting in malformed data and/or errors.

You can read more about Electron processes [here](https://medium.com/@ccnokes/deep-dive-into-electrons-main-and-renderer-processes-7a9599d5c9e2).

<hr/>

[Back to Top]


<br/>
<br/>


### What data types may be stored?

You may set a key path to any of the following data types/structures supported by [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON):

* `Object`
* `Array`
* `boolean`
* `null`
* `number`
* `string`

Note that this does mean that `Date` types are _not_ supported. Either simply store a numeric unix timestamp using `Date.now()`, or convert dates back into `Date` types using `new Date()`. Example:

```ts
await settings.set('user.lastLogin', new Date());

const lastLogin = await settings.get('user.lastLogin');
const lastLoginDate = new Date(lastLogin);
```

<hr/>

[Back to Top]


<br/>
<br/>


### Do I need to wait for `app.whenReady()`?

Absolutely! Electron Settings reads and writes to your app's user data folder (See: [Where is the settings file saved?](#where-is-the-settings-file-saved)), and it's possible for this path to change before the app is ready. By waiting for `app.whenReady()` to resolve, we can be certain that the settings are being saved where we'd expect them to be.

Example:

```js
const { app } = require('electron');
const settings = require('electron-settings');

app.whenReady().then(async () => {
  const obj = await settings.get();
});
```

<hr/>

[Back to Top]


<br/>
<br/>






[Wiki Home]: ../wiki
[Back to Top]: #table-of-contents