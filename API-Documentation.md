### Table of Contents

* [Electron Settings]
  * [Class: `Settings`][class_settings]
    * [`has()`][method_has]
    * [`set()`][method_set]
    * [`setAll()`][method_set-all]
    * [`get()`][method_get]
    * [`getAll()`][method_get-all]
    * [`delete()`][method_delete]
    * [`deleteAll()`][method_delete-all]
    * [`watch()`][method_watch]
    * [`setPath()`][method_set-path]
    * [`clearPath()`][method_clear-path]
    * [`file()`][method_file]
  * [Class: `Observer`][class_observer]
    * [`dispose()`][method_dispose]



<hr/>
<br/>

Electron Settings
=================

<br/>
<br/>

Class: Settings
---------------

<br/>

### has()

**`settings.has(keyPath):boolean`**

Returns a boolean indicating whether the settings object contains the given key path.

<hr/>

**Parameters**

* **`keyPath`** *String*

<hr/>

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Checks if the settings contains the key path `"foo.bar"`.
```js
settings.has('foo.bar');
// => true
```

Checks if the settings contains the key path `"qux"`.
```js
settings.has('qux');
// => false
```

<hr/>

[Back to Top]


<br/>
<br/>


### set()

**`settings.set(keyPath, value[, options]):Settings`**

Sets the value at the given key path and returns the [Settings][class_settings] instance. Chainable. See also: [`setAll()`][method_set-all].

***

**Parameters**

* **`keyPath`** *String* - The path to the key whose value we wish to set. This key need not already exist.
* **`value`** *Any* - The value to set the key at the chosen key path to. This must be a data type supported by JSON: an object, array, string, number, boolean, or `null`.
* **`options`** *Object* (optional)
  * `prettify` *Boolean* (optional) - Prettify the JSON output. Defaults to `false`.

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Changes the value at the key path `"foo.bar"` from `"baz"` to `"qux"`.
```js
settings.set('foo.bar', 'qux');

settings.get('foo.bar');
// => "qux"
```

Sets the value at the key path `"nice"`.
```js
settings.set('nice', 'aqpw');

settings.get('nice');
// => "hotness"
```

<hr/>

[Back to Top]


<br/>
<br/>


### setAll()

**`settings.setAll(obj[, options]):Settings`**

Sets all settings and returns the [Settings][class_settings] instance. Chainable. See also: [`set()`][method_set].

***

**Parameters**

* **`obj`** *Object* - The new settings object.
* **`options`** *Object* (optional)
  * `prettify` *Boolean* (optional) - Prettify the JSON output. Defaults to `false`.

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Sets all settings.
```js
settings.setAll({ new: 'hotness' });

settings.getAll();
// => { "new": "hotness" }
```

<hr/>

[Back to Top]


<br/>
<br/>


### get()

**`settings.get(keyPath[, defaultValue]):any`**

Returns the value at the given key path, or sets the value at that key path to the default value, if provided, if the key does not exist. See also: [`getAll()`][method_get-all].

***

**Parameters**

* **`keyPath`** *String*
* **`defaultValue`** *Any* - The value to apply if the setting does not already exist.

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Gets the value at `"foo"`.
```js
settings.get('foo');
// => { "bar": "baz" }
```

Gets the value at `"foo.bar"`.
```js
settings.get('foo.bar');
// => "baz"
```

Gets the value at `"qux"`.
```js
settings.get('qux');
// => undefined
```

Gets the value at `"aqpw"`, with a default fallback.
```js
settings.get('aqpw', 'nice');
// => "nice"
```

<hr/>

[Back to Top]

<br/>
<br/>


### getAll()

**`settings.getAll():Object`**

Returns all settings. See also: [`get()`][method_get].

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Gets all settings.
```js
settings.getAll();
// => { "foo": { "bar": "baz" } }
```

<hr/>

[Back to Top]


<br/>
<br/>


### delete()

**`settings.delete(keyPath[, options]):Settings`**

Deletes the key and value at the given key path and returns the [Settings][class_settings] instance. Chainable. See also: [`deleteAll()`][method_delete-all].

***

**Parameters**

* **`keyPath`** *String*
* **`options`** *Object* (optional)
  * `prettify` *Boolean* (optional) - Prettify the JSON output. Defaults to `false`.

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Deletes `"foo.bar"`.
```js
settings.delete('foo.bar');

settings.get('foo');
// => {}
```

<hr/>

[Back to Top]


<br/>
<br/>


### deleteAll()

**`settings.deleteAll([options]):Settings`**

Deletes all settings and returns the [Settings][class_settings] instance. Chainable. See also: [`delete()`][method_delete].

***

**Parameters**

* **`options`** *Object* (optional)
  * `prettify` *Boolean* (optional) - Prettify the JSON output. Defaults to `false`.

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Deletes all settings.
```js
settings.deleteAll();

settings.getAll();
// => {}
```

<hr/>

[Back to Top]


<br/>
<br/>


### watch()

**`settings.watch(keyPath, handler):Observer`**

Returns an [Observer][class_observer] instance which watches the given key path for changes and calls the given handler if the value changes. To unsubscribe from changes, call [`observer.dispose()`][method_dispose].

***

**Parameters**

* **`keyPath`** *String* - The path to the key that we wish to watch for changes.
* **`handler`** *Function* - The callback that will be invoked if the value at the chosen key path changes. The context of this callback is that of the observer instance. The handler passes the following as arguments:
  * `newValue` *Any*
  * `oldValue` *Any*

***

**Examples**

Given:
```json
{
  "foo": {
    "bar": "baz"
  }
}
```

Watch the key path `"foo.bar"`.
```js
settings.watch('foo.bar', (newValue, oldValue) => {
  console.log(newValue);
  // => "qux"
});

settings.set('foo.bar', 'qux');
```

Dispose the key path watcher after it is created.
```js
const observer = settings.watch('foo', newValue => {
  // body...
});

observer.dispose();
```

Dispose the key path watcher once the key is deleted.
```js
settings.watch('foo', function handler(newValue) {
  if (newValue === undefined) {
    this.dispose();
  }
});

settings.delete('foo');
```

<hr/>

[Back to Top]


<br/>
<br/>


### setPath()

**`settings.setPath(filePath):Settings`**

Sets a custom settings file path. By default, the settings file is stored in your app's [user data directory](http://electron.atom.io/docs/api/app/#appgetpathname) in a file called `Settings`, but this method allows you to change this.

**Note:** This method should be used cautiously, as it may have unintended consequences. In general, this method should only be used for debug purposes, and _not_ in production apps.

***

**Parameters**

* **`filePath`** *String* - An absolute path to the settings file where the user data will be saved.

***

**Examples**

Get the path to the settings file.
```js
settings.setPath('/Users/Nathan/Sites/tmp/custom.json');

settings.file();
// => /Users/Nathan/Sites/tmp/custom.json
```

<hr/>

[Back to Top]


<br/>
<br/>


### clearPath()

**`settings.clearPath():Settings`**

Clears the custom settings file path, if it exists. See [`setPath()`][method_set-path].

***

**Examples**

Get the path to the settings file.
```js
settings.clearPath();

settings.file();
// => /Users/Nathan/Library/Application\ Support/MyApp/Settings
```

<hr/>

[Back to Top]


<br/>
<br/>


### file()

**`settings.file():string`**

Returns the absolute path to where the settings file is or will be stored.

In general, the settings file is stored in your app's [user data directory](http://electron.atom.io/docs/api/app/#appgetpathname) in a file called `Settings`. The default user data directory for your system can be found below.

* **MacOS**

    If you're running macOS, your app's default user data directory is `~/Library/Application\ Support/<Your App>`.

* **Windows**

    If you're running Windows, your app's default user data directory is `%APPDATA%/<Your App>`.

* **Linux**

    If you're running Linux, your app's default user data directory is either `$XDG_CONFIG_HOME/<Your App>` or `~/.config/<Your App>`.

<br/>

If you wish, you may change your app's default user data directory by calling Electron's [`app.setPath()`](https://electron.atom.io/docs/api/app/#appsetpathname-path) method before the `ready` event of the `app` module is emitted, but this is **not recommended**, as it will likely cause unintended consequences. You may also change the location of the settings file path by using [`setPath()`][method_set-path].

***

**Examples**

Get the path to the settings file.
```js
settings.file();
// => /Users/Nathan/Application\ Support/MyApp/Settings
```

<hr/>

[Back to Top]


<br/>
<br/>


Class: Observer
---------------

<br/>

### dispose()

**`observer.dispose():void`**

Disposes of this Observer instance. Has no return value.

***

**Examples**

Spawns a new key path Observer, then disposes of it once the value has changed.
```js
settings.watch('foo', function handler(newValue) {
  // Do something...
  this.dispose();
});
```

Spawns a new key path Observer, then disposes of it after ten seconds.
```js
const observer = settings.watch('foo', newValue => {
  // Do something...
});

setTimeout(() => {
  observer.dispose();
}, 1000 * 10)
```

<hr/>

[Back to Top]


<br/>
<br/>










[Wiki Home]: ../wiki
[Back to Top]: #table-of-contents
[Electron Settings]: #electron-settings

[class_observer]: #class-observer
[class_settings]: #class-settings

[method_clear-path]: #clearpath
[method_delete]: #delete
[method_delete-all]: #deleteall
[method_dispose]: #dispose
[method_file]: #file
[method_get]: #get
[method_get-all]: #getall
[method_has]: #has
[method_set]: #set
[method_set-all]: #setall
[method_set-path]: #setpath
[method_watch]: #watch