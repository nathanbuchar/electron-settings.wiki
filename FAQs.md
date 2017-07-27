### Table of Contents

* [What is a "key path"?](#what-is-a-key-path)
* [Where is the settings file saved?](#where-is-the-settings-file-saved)
    * [Can I change this?](#can-i-change-this)
* [Can I use electron-settings in both the main and renderer processes?](#can-i-use-electron-settings-in-both-the-main-and-renderer-processes)
* [What data types may be stored?](#what-data-types-may-be-stored)
* [Do I need to wait for `app.on('ready')`?](#do-i-need-to-wait-for-apponready)


<hr/>
<br/>


### What is a "key path"?

A key path is the string equivalent of [dot notation](http://www.dev-archive.net/articles/js-dot-notation/) in JavaScript. For example, if you have the following object, …

```js
const obj = {
  foo: {
    bar: 'baz'
  }
};
```

… you can access the value of the key `"bar"` in regular JavaScript by traversing the tree using object dot notation, like so:

```js
console.log(obj.foo.bar);
// => "baz"
```

Similarly with electron-settings, you are reading and writing to a JSON object, and a key path is just a string that points to a specific key within that object—essentially using object dot notation in string form.

```js
const settings = require('electron-settings');

settings.set('foo', { bar: 'baz' });

settings.get('foo.bar');
// => "baz"
```

With this functionality, you do not just have to set top-level keys like you would with LocalStorage, you can deeply nest properties like you would with any other object in JavaScript.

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

As of electron-settings v3.1.0 (rel. Jun. 4, 2017), you may change this using the [`setPath()`](https://github.com/nathanbuchar/electron-settings/wiki/API-Documentation#setpath) method. Just note: This method should be used cautiously, as it may have unintended consequences. In general, this method should only be used for debug purposes, and _not_ in production apps.

Alternatively, you may change your app's default user data directory by calling Electron's [`app.setPath()`](https://electron.atom.io/docs/api/app/#appsetpathname-path) method before the `ready` event of the `app` module is emitted, but this is **not recommended**, as it will likely cause unintended consequences.

<hr/>

[Back to Top]


<br/>
<br/>


### Can I use electron-settings in both the main and renderer processes?

**Cautiously.** Electron runs in multiple different processes: one main process, and a renderer process for each browser window. The memory and resources for each process are isolated from each other, meaning they possess their own unique instances of each module—including electron-settings. Because of this, it's possible for the any of the electron-settings instances to access the settings file at the same time and collide, resulting in malformed data and/or errors.

There are a couple of solutions to mitigate this situation:

1. Only use electron-settings in the main process, or use it very sparingly in any of the renderer processes. This lowers the chance of collision, but it is not fool proof.

2. When requiring electron-settings in the renderer process, use `remote.require()`. This imports the electron-settings instance from the main process, ensuring that more than one unique electron-settings instances don't exist simultaneously.

    ```js
    // main.js

    const settings = require('electron-settings');
    ```

    ```js
    // renderer.js

    const settings = require('electron').remote.require('electron-settings');
    ```

You can read more about Electron processes [here](https://medium.com/@ccnokes/deep-dive-into-electrons-main-and-renderer-processes-7a9599d5c9e2).

<hr/>

[Back to Top]


<br/>
<br/>


### What data types may be stored?

You may set a key path to any of the following data types/structures supported by [JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON):

* `Object`
* `Array`
* `Boolean`
* `Null`
* `Number`
* `String`

<hr/>

[Back to Top]


<br/>
<br/>


### Do I need to wait for `app.on('ready')`?

Absolutely! electron-settings reads and writes to your app's user data folder (See: [Where is the settings file saved?](#where-is-the-settings-file-saved)). This path can be changed, but only before the `ready` event of the `app` module is emitted. Once electron-settings is initialized, this path is cached for the lifetime of the module, so in order to ensure that it is correct, it is recommended to `require` electron-settings within `app.on('ready')`.

I recommend this pattern:

```js
// index.js

const { app } = require('electron');

app.on('ready', () => {
  require('./main');
});
```

```js
// main.js

const settings = require('electron-settings');

settings.set('foo', 'bar');

...
```

This ensures that all of your application logic is loaded once the app is ready.

<hr/>

[Back to Top]


<br/>
<br/>






[Wiki Home]: ../wiki
[Back to Top]: #table-of-contents