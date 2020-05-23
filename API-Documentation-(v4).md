###### Table of Contents

* [Methods](#methods)
  * [`file()`](#file)
  * [`configure()`](#configure)
  * [`has()`](#has)
  * [`hasSync()`](#hassync)
  * [`get()`](#get)
  * [`getSync()`](#getsync)
  * [`set()`](#set)
  * [`setSync()`](#setsync)
  * [`unset()`](#unset)
  * [`unsetSync()`](#unsetsync)

<br/>
<hr/>
<br/>

# Methods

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

<br/>

## has()

**`settings.has(path: Path): Promise<boolean>`**

Checks if the given path is a property in the settings. For sync, see [`hasSync()`](#hassync).

See also: [`lodash.has()`](https://lodash.com/docs/4.17.15#has).

###### Examples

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

* Check if the value at `color.name` exists.
  
  ```ts
  const exists = await settings.has('color.name');
  // => true
  ```

* Check if the value at `color.hue` exists.
  
  ```ts
  const h = 'hue';
  const exists = await settings.has(['color', h]);
  // => false
  ```

* Check if the value at `color.code.rgb[1]` exists.

  ```ts
  const exists = await settings.has('color.code.rgb[1]');
  // => true
  ```

<br/>

## hasSync()

**`settings.hasSync(path: Path): boolean`**

Checks if the given path is a property in the settings. For async, see [`has()`](#has).

See also: [`lodash.has()`](https://lodash.com/docs/4.17.15#has).

###### Examples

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

* Check if the value at `color.name` exists.
  
  ```ts
  const exists = settings.hasSync('color.name');
  // => true
  ```

* Check if the value at `color.hue` exists.
  
  ```ts
  const h = 'hue';
  const exists = settings.hasSync(['color', h]);
  // => false
  ```

* Check if the value at `color.code.rgb[1]` exists.

  ```ts
  const exists = settings.hasSync('color.code.rgb[1]');
  // => true
  ```

<br/>

## get()

**`settings.get(path?: Path): Promise<any>`**

Gets the property value at the given path, or gets all settings if no path is given. For sync, see [`getSync()`](#getsync).

See also: [`lodash.get()`](https://lodash.com/docs/4.17.15#get).

###### Examples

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

* Get the value at `color.name`.
  
  ```ts
  const value = await settings.get('color.name');
  // => "cerulean"
  ```

* Try to get the value at `color.hue`.
  
  ```ts
  const h = 'hue';
  const exists = await settings.get(['color', h]);
  // => undefined
  ```

* Get the value at `color.code.rgb[1]`.

  ```ts
  const value = await settings.get('color.code.rgb[1]');
  // => 179
  ```

* Get all the settings.

  ```ts
  const obj = await settings.get();
  ```

<br/>

## getSync()

**`settings.getSync(path?: Path): any`**

Gets the property value at the given path, or gets all settings if no path is given. For async, see [`get()`](#get).

See also: [`lodash.get()`](https://lodash.com/docs/4.17.15#get).

###### Examples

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

* Get the value at `color.name`.
  
  ```ts
  const value = settings.getSync('color.name');
  // => "cerulean"
  ```

* Try to get the value at `color.hue`.
  
  ```ts
  const h = 'hue';
  const exists = settings.hasSync(['color', h]);
  // => undefined
  ```

* Get the value at `color.code.rgb[1]`.

  ```ts
  const value = settings.getSync('color.code.rgb[1]');
  // => 179
  ```

* Get all the settings.

  ```ts
  const obj = settings.getSync();
  ```

<br/>

## set()

**`settings.set(...args: [Object] | [Path, any]): Promise<void>`**

Sets the property value at the given path, or sets all settings if no path is given. For sync, see [`setSync()`](#setsync).

See also: [`lodash.set()`](https://lodash.com/docs/4.17.15#set).

###### Examples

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

* Change the value of `color.name` to `sapphire`.
  
  ```ts
  await set('color.name', 'sapphire');

  const value = await get('color.name');
  // => "sapphire"
  ```

* Set the value of `color.hue` to `blue-ish`.
  
  ```ts
  const h = 'hue';
  await set(['color', h], 'blue-ish');

  const value = await get(['color', h]);
  // => "blue-ish"
  ```

* Change the value of `color.code`.

  ```ts
  await set('color.code', {
    rgb: [16, 31, 134],
    hex: '#101F86' 
  });

  const value = await get('color.code.rgb[1]');
  // => 31"
  ```

* Set all settings.

  ```ts
  await set({ aqpw: 'nice' });
  ```

<br/>

## setSync()

**`settings.setSync(...args: [Object] | [Path, any]): void`**

Sets the property value at the given path, or sets all settings if no path is given. For async, see [`set()`](#set).

See also: [`lodash.set()`](https://lodash.com/docs/4.17.15#set).

###### Examples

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

* Change the value of `color.name` to `sapphire`.
  
  ```ts
  setSync('color.name', 'sapphire');

  const value = getSync('color.name');
  // => "sapphire"
  ```

* Set the value of `color.hue` to `blue-ish`.
  
  ```ts
  const h = 'hue';
  setSync(['color', h], 'blue-ish');

  const value = getSync(['color', h]);
  // => "blue-ish"
  ```

* Change the value of `color.code`.

  ```ts
  setSync('color.code', {
    rgb: [16, 31, 134],
    hex: '#101F86' 
  });

  const value = getSync('color.code.rgb[1]');
  // => 31"
  ```

* Set all settings.

  ```ts
  setSync({ aqpw: 'nice' });
  ```

<br/>

## unset()

**`settings.unset(path?: Path): Promise<void>`**

Unsets the property at the given path, or unsets all settings if no path is given. Note that unsetting all settings will not delete the settings file. For sync, see [`unsetSync()`](#unsetsync).

See also: [`lodash.unset()`](https://lodash.com/docs/4.17.15#unset).

###### Examples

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

* Unset the property `color.name`.
  
  ```ts
  await settings.unset('color.name');

  await settings.get('color.name');
  // => undefined
  ```

* Unset the property `color.code.rgba[1]`.

  ```ts
  await settings.unset('color.code.rgba[1]');

  await settings.get('color.code.rgb');
  // => [0, undefined, 230]
  ```

* Unset all settings.

  ```ts
  await settings.unset();
  ```

<br/>

## unsetSync()

**`settings.unsetSync(path?: Path): void`**

Unsets the property at the given path, or unsets all settings if no path is given. Note that unsetting all settings will not delete the settings file. For async, see [`unset()`](#unset).

See also: [`lodash.unset()`](https://lodash.com/docs/4.17.15#unset).

###### Examples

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

* Unset the property `color.name`.
  
  ```ts
  settings.unsetSync('color.name');

  settings.getSync('color.name');
  // => undefined
  ```

* Unset the property `color.code.rgba[1]`.

  ```ts
  settings.unsetSync('color.code.rgba[1]');

  settings.getSync('color.code.rgb');
  // => [0, undefined, 230]
  ```

* Unset all settings.

  ```ts
  settings.unsetSync();
  ```