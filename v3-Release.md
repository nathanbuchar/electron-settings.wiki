[Electron Settings] » [Wiki Home] » **v3.0.0**

<hr/>

Electron-settings v3 was just released! Here's what you need to know.


Contents
========

* [Goal](#goal)
* [Global Changes](#global-changes)
    * [Bye Bye, Async](#bye-bye-async)
    * [Atomic Saving](#atomic-saving)
    * [Default Settings](#default-settings)
* [Changes to Methods](#changes-to-methods)
    * [Deleted](#deleted)
    * [Added](#added)
    * [Changed](#changed)


<hr/>
<br/>


Goal
====

The goal of electron-settings v3 was to strip away a lot of the weight that made this project a headache at times, and return it back to its core: **a simple settings manager that reads and writes settings to the disk.** 🙌 

I have kept in the key features that I love about electron-settings, and what I believe sets it apart from the competition. Namely the ability to read and write properties using "key paths", as was implemented by Atom's own internal configuration manager. This approach is much more dynamic and extensible, and not nearly as limiting as LocalStorage.

Additionally, key path watchers (or observers, as they were previously called) are sticking around and not going anywhere. They're a great tool for increasing the modularity of your project, by allowing individual modules to subscribe to the settings they care about without the bloat of having to communicate between modules when a settings has been changed. This is how Atom is structured, and I think it's a great approach to user settings management.

Electron-settings was one of the first settings managers in the Electron scene and has since seen growth far exceeding my expectations, and for this I am very thankful. 🖖


<br/>
<br/>


Global Changes
==============

* ### Bye Bye, Async

    From here on out, all methods are synchronous.

    One of my gripes about <v3 were the technical headaches caused by asynchronous saving and promises. Not only was the framework incredibly Promise heavy, one common issue is that it's not unheard for a user to run `settings.set()` in two different places simultaneously, and then run into conflicts and corrupted data. I suppose a solution would be to add some sort of queueing system, but that's going down quite a rabbit hole.

    All async methods have been replaced by their sync counterparts, and all explicitly synchronous methods (like `setSync()`) methods have been removed.


* ### Atomic Saving

    Since there is no longer async saving, atomic saving is no longer necessary and this the `atomicSaving` option has been removed.


* ### Default Settings

    Electron-settings is about giving you the tools you need to do what you need to do. Methods like `defaults()`, `applyDefaults()`, and `resetToDefaults()` added unnecessary weight and I believe should ultimately be handled by the end user.


<br/>
<br/>


Changes to Methods
==================

Deleted
-------

* ### ~~`hasSync()`~~
    
    This method has been removed and replaced by [`has()`](#has).

* ### ~~`getSync()`~~
    
    This method has been removed and replaced by [`get()`](#get).

* ### ~~`setSync()`~~
    
    This method has been removed and replaced by [`set()`](#set).

* ### ~~`deleteSync()`~~
   
    This method has been removed and replaced by [`delete()`](#delete).

* ### ~~`clear()`~~
   
    This method has been removed and replaced by a synchronous version called [`deleteAll()`](#deleteall).

* ### ~~`clearSync()`~~
   
    This method has been removed and replaced by [`deleteAll()`](#deleteall).

* ### ~~`observe()`~~
    
    This method has been removed and replaced by [`watch()`](#watch).

* ### ~~`pathToSettingsFile()`~~
    
    This method has been removed and replaced by [`file()`](#file).

* ### ~~`configure()`~~
* ### ~~`applyDefaults()`~~
* ### ~~`applyDefaultsSync()`~~
* ### ~~`resetToDefaults()`~~
* ### ~~`resetToDefaultsSync()`~~
* ### ~~`settingsFileExists()`~~


<br/>
<br/>


Added
-----

* ### `getAll()`
    
    `settings.getAll():Object`

    This returns the entire settings object. Previously, this was done by calling [`get()`](#get) without a first parameter.
    
    **Example**
    
    ```js
    const obj = settings.getAll();
    ```

* ### `setAll()`
    
    `settings.setAll(obj[, options])`

    This sets the entire settings object. Previously, this was done by calling [`set()`](#set) without a first parameter.
    
    **Example**
    
    ```js
    settings.setAll({foo: 'bar'});
    ```

* ### `deleteAll()`
    
    `settings.deleteAll([options])`

    This deletes the entire settings object. Previously, this was done by calling `clear()` or `clearSync()`.
    
    **Example**
    
    ```js
    settings.deleteAll();
    ```

* ### `watch()`
    
    `settings.watch(keyPath, handler):Observer`

    This watches a key path for changes. This replaces `observe()` and acts exactly the same, except that instead of passing an object into the `handler` callback, it passes two arguments, `newValue`, and `oldValue`.
    
    **Example**
    
    ```js
    settings.watch('foo', (newValue, oldValue) => {
        // body...
    });
    ```

* ### `file()`
    
    `settings.file(keyPath, handler):string`

    This returns the absolute path to where the settings file is or will be stored. This replaces `pathToSettingsFile()`.
    
    **Example**
    
    ```js
    const settingsFilePath = settings.file();
    ```


<br/>
<br/>


Changed
-------

* ### `has()`

    **What's changed?**

    * No longer returns a Promise.   
    * No longer asynchronous.
    
    ***
    
    **Previously**

    `settings.has(keyPath):Promise`
    
    ```js
    settings.has('foo').then(exists => {
      console.log(exists);
    });
    ```

    **Now**
    
    `settings.has(keyPath):boolean`
    
    ```js
    const exists = settings.has(keyPath);
    
    console.log(exists);
    ```

* ### `get()`

    **What's changed?**

    * No longer returns a Promise.   
    * No longer asynchronous.
    * A key path must be passed in as the first parameter. Previously omitting the key path would return the entire settings object. This functionality has been replaced with `getAll()`.
    
    ***
    
    **Previously**

    `settings.get(keyPath):Promise`
    
    ```js
    settings.get('foo').then(value => {
        console.log(value);
    });
    ```

    **Now**
    
    `settings.get(keyPath):any`
    
    ```js
    const value = settings.get('foo');

    console.log(value);
    ```

* ### `set()`

    **What's changed?**

    * No longer returns a Promise.   
    * No longer asynchronous.
    * A key path must be passed in as the first parameter. Previously omitting the key path would return the entire settings object. This functionality has been replaced with `setAll()`.
    
    ***
    
    **Previously**

    `settings.set(keyPath, value[, options]):Promise`
    
    ```js
    settings.set('foo', 'bar').then(() => {
        // body...
    });
    ```

    **Now**
    
    `settings.set(keyPath, value[, options]):void`
    
    ```js
    settings.set('foo', 'bar');
    ```

* ### `delete()`

    **What's changed?**

    * No longer returns a Promise.   
    * No longer asynchronous.
    
    ***

    **Previously**

    `settings.delete(keyPath[, options]):Promise`
   
    ```js
    settings.delete('foo').then(() => {
        // body...
    });
    ```

    **Now**
    
    `settings.delete(keyPath[, options])`
    
    ```js
    settings.delete('foo');
    ```


<br/>
<br/>







[Electron Settings]: ../
[Wiki Home]: ../wiki