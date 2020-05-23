###### Table of Contents

* [Methods](#methods)
  * [`has()`](#has)
  * [`hasSync()`](#hassync)
  * [`get()`](#get)
  * [`getSync()`](#getsync)
  * [`set()`](#set)
  * [`setSync()`](#setsync)
  * [`unset()`](#unset)
  * [`unsetSync()`](#unsetsync)
  * [`file()`](#file)
  * [`configure()`](#configure)

<br/>
<hr/>
<br/>

# Methods

## has()

**`settings.has(keyPath: KeyPath): Promise<boolean>`**

Checks if the given key path exists. For sync, see [`hasSync()`](#hassync).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Check if the value at `favColor.name` exists.
  
  ```ts
  const exists = await settings.has('favColor.name');
  // => true
  ```

* Check if the value at `favColor.code.rgb[1]` exists.

  ```ts
  const exists = await settings.has('favColor.code.rgb[1]');
  // => true
  ```

<br/>

## hasSync()

**`settings.hasSync(keyPath: KeyPath): boolean`**

Checks if the given key path exists. For async, see [`has()`](#has).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Check if the value at `favColor.name` exists.
  
  ```ts
  const exists = settings.hasSync('favColor.name');
  // => true
  ```

* Check if the value at `favColor.code.rgb[1]` exists.

  ```ts
  const exists = settings.hasSync('favColor.code.rgb[1]');
  // => true
  ```

<br/>

## get()

**`settings.get(keyPath?: KeyPath): Promise<any>`**

Gets the value at the given key path, or gets all settings if no key path is given. For sync, see [`getSync()`](#getsync).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Get the value at `favColor.name`.
  
  ```ts
  const value = await settings.get('favColor.name');
  // => "cerulean"
  ```

* Get the value at `favColor.code.rgb[1]`.

  ```ts
  const value = await settings.get('favColor.code.rgb[1]');
  // => 179
  ```

* Get all the settings.

  ```ts
  const obj = await settings.get();
  ```

<br/>

## getSync()

**`settings.getSync(keyPath?: KeyPath): any`**

Gets the value at the given key path, or gets all settings if no key path is given. For async, see [`get()`](#get).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Get the value at `favColor.name`.
  
  ```ts
  const value = settings.getSync('favColor.name');
  // => "cerulean"
  ```

* Get the value at `favColor.code.rgb[1]`.

  ```ts
  const value = settings.getSync('favColor.code.rgb[1]');
  // => 179
  ```

* Get all the settings.

  ```ts
  const obj = settings.getSync();
  ```

<br/>

## set()

**`settings.set(...args: [Object] | [KeyPath, any]): Promise<void>`**

Sets the value at the given key path, or sets all settings if no key path is given. For sync, see [`setSync()`](#setsync).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Change the value of `favColor.name` to `sapphire`.
  
  ```ts
  await set('favColor.name', 'sapphire');

  const value = await get('favColor.name');
  // => "sapphire"
  ```

* Change the value of `favColor.code`.

  ```ts
  await set('favColor.code', {
    rgb: [16, 31, 134],
    hex: '#101F86' 
  });

  const value = await get('favColor.code.rgb[1]');
  // => 31"
  ```

* Set all settings.

  ```ts
  await set({ aqpw: 'nice' });
  ```

<br/>

## setSync()

**`settings.setSync(...args: [Object] | [KeyPath, any]): void`**

Sets the value at the given key path, or sets all settings if no key path is given. For async, see [`set()`](#set).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Change the value of `favColor.name` to `sapphire`.
  
  ```ts
  setSync('favColor.name', 'sapphire');

  const value = getSync('favColor.name');
  // => "sapphire"
  ```

* Change the value of `favColor.code`.

  ```ts
  setSync('favColor.code', {
    rgb: [16, 31, 134],
    hex: '#101F86' 
  });

  const value = getSync('favColor.code.rgb[1]');
  // => 31"
  ```

* Set all settings.

  ```ts
  setSync({ aqpw: 'nice' });
  ```

<br/>

## unset()

**`settings.unset(keyPath?: KeyPath): Promise<void>`**

Unsets the value at the given key path, or unsets all settings if no key path is given. Note that unsetting all settings will not delete the settings file. For sync, see [`unsetSync()`](#unsetsync).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Unset the value of `favColor.name`.
  
  ```ts
  await settings.unset('favColor.name');

  await settings.get('favColor.name');
  // => undefined
  ```

* Unset the value of `favColor.code.rgba[1]`.

  ```ts
  await settings.unset('favColor.code.rgba[1]');

  await settings.get('favColor.code.rgb');
  // => [0, undefined, 230]
  ```

* Unset all settings.

  ```ts
  await settings.unset();
  ```

<br/>

## unsetSync()

**`settings.unsetSync(keyPath?: KeyPath): void`**

Unsets the value at the given key path, or unsets all settings if no key path is given. Note that unsetting all settings will not delete the settings file. For async, see [`unset()`](#unset).

###### Examples

Given:

```json
{
  "favColor": {
    "name": "cerulean",
    "code": {
      "rgb": [0, 179, 230],
      "hex": "#003BE6"
    }
  }
}
```

* Unset the value of `favColor.name`.
  
  ```ts
  settings.unsetSync('favColor.name');

  settings.getSync('favColor.name');
  // => undefined
  ```

* Unset the value of `favColor.code.rgba[1]`.

  ```ts
  settings.unsetSync('favColor.code.rgba[1]');

  settings.getSync('favColor.code.rgb');
  // => [0, undefined, 230]
  ```

* Unset all settings.

  ```ts
  settings.unsetSync();
  ```

<br/>

## file()

**`settings.file(): string`**

Returns the path to the settings file.

In general, the settings file is stored in your app's [user data directory](https://www.electronjs.org/docs/api/app#appgetpathname) in a file called `settings.json`. The default user data directory for your system can be found below.

* **MacOS**

    If you're running macOS, your app's default user data directory is `~/Library/Application\ Support/<Your App>`.

* **Windows**

    If you're running Windows, your app's default user data directory is `%APPDATA%/<Your App>`.

* **Linux**

    If you're running Linux, your app's default user data directory is either `$XDG_CONFIG_HOME/<Your App>` or `~/.config/<Your App>`.

<br/>

If you wish, you may change the name or location of the settings file using [`configure()`](#configure).

###### Example

Get the path to the settings file.

```ts
settings.file();
// => /home/nathan/.config/MyApp/settings.json
```

<br/>

## configure()

**`settings.configure(config: Object): void`**

Sets the configuration for Electron Settings. Use this to modify the settings file name, location, Electron instance, etc. Calling `configure()` a second time will overwrite previous configurations.

###### Options

* `atomicSave` (_boolean_)

  Whether to save the settings atomically. Defaults to `true`.

* `dir` (_string_)

  The path to the settings directory. Defaults to your app's [user data directory](https://www.electronjs.org/docs/api/app#appgetpathname).

* `electron` (_Electron_)

  A custom Electron instance to use. Great for testing!

* `fileName` (_string_)

  The name of the settings file. Defaults to `settings.json`.

* `numSpaces` (_number_)

  The number of spaces to use when stringifying the data before saving to disk. For example, setting this to `2` will cause Electron Settings to pretty-print the settings to `settings.json` using 2 spaces. Setting this to `0` will minify the settings data. Defaults to `0`. 

###### Example

Get the path to the settings file.

```ts
settings.configure({
  fileName: 'my-cool-settings.json',
  numSpaces: 2
});
```