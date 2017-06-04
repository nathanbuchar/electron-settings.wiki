All notable changes to this project will be documented in this file.		
This project adheres to [Semantic Versioning](http://semver.org/).

<br/>

v3.1.1 - Jun. 4, 2017
---------------------
* Updates `setPath()` and `clearPath()` methods so that they're chainable. ([`052c577`](https://github.com/nathanbuchar/electron-settings/commit/052c577c2ec182f8a8128693b81cf12b881f26b0))

v3.1.0 - Jun. 4, 2017
---------------------
* Adds `setPath()` and `clearPath()` methods. Fixes [#84](https://github.com/nathanbuchar/electron-settings/issues/84). ([`2e7df11`](https://github.com/nathanbuchar/electron-settings/commit/2e7df11669294894be29da1dbafca3efbe375216))
* Adds `.git` extension to git URL in `package.json`. ([`206bae0`](https://github.com/nathanbuchar/electron-settings/commit/206bae0855ff519bd6cad165ae16adb5f6cc0769))
* Adds `package-lock.json` file for npm@v5. ([`85a634b`](https://github.com/nathanbuchar/electron-settings/commit/85a634b9383b01163618e03c2b37458e6105b96e))
* Updates dependencies. ([`b6ae6ae`](https://github.com/nathanbuchar/electron-settings/commit/b6ae6ae01b0c373c641417512510be26d64ab8ad))

v3.0.14 - Apr. 4, 2017
----------------------
* Updated the README.

v3.0.13 - Apr. 4, 2017
----------------------
* Removed `deep-equal` dependency. ([`207c867`](https://github.com/nathanbuchar/electron-settings/commit/207c8670d2b80eee4f4be9a0dd9109d1ee1e3684))

v3.0.12 - Apr. 3, 2017
----------------------
* Updated `set()`, `setAll()`, `delete()`, and `deleteAll()` so that they return `this`, thus making them chainable. ([`9cb8aea`](https://github.com/nathanbuchar/electron-settings/commit/9cb8aea76413c6f9b47e47d60dbc2d472f3a3f97), [`f2ee50e`](https://github.com/nathanbuchar/electron-settings/commit/f2ee50ef65a30d6caa230ec88c35eab4cb464637))
* Updated License years.
* Removed the `fs-extra` dependency and replaces it with `jsonfile`, since `fs-extra` was only being used as a middleman and adding unnecessary weight. ([`87279cd`](https://github.com/nathanbuchar/electron-settings/commit/87279cd65a5cebd8b1ed9ef3fb14dc4848569c81))

v3.0.11 - Apr. 3, 2017
----------------------
* Added an additional test to ensure that the watcher handler is called even when the file is modified by an external source. ([`28ac8d5`](https://github.com/nathanbuchar/electron-settings/commit/28ac8d5ca7c7593f782909c3249eee959b8bcac5))
* Fixed an issue that prevented `watch()` from working if a `set` or `delete` was not performed prior to creating a key path observer. Fixes [#75](https://github.com/nathanbuchar/electron-settings/issues/75). ([`d6e5ebd`](https://github.com/nathanbuchar/electron-settings/commit/d6e5ebd72ea4a5602ec52d1d3a1dc039d9126062))
* Updated argument checks to refer to the parameter index (`"first"` or `"second"`, e.g.) instead of the name of the param (`"key path"`, e.g.). ([`084adbb`](https://github.com/nathanbuchar/electron-settings/commit/084adbbf4245708bef4794b152b78e074837d52e))

v3.0.10 - Mar. 31, 2017
-----------------------
* Updated README.

v3.0.9 - Mar. 31, 2017
----------------------
* Updated README.

v3.0.8 - Mar. 30, 2017
----------------------
* Added comments to headers. ([`9e38d40`](https://github.com/nathanbuchar/electron-settings/commit/9e38d40b752748d4d0cd5dbc942f9be1e5654f9c))
* Updated Travis configuration. ([`3e34a62`](https://github.com/nathanbuchar/electron-settings/commit/3e34a627054e52bcbf431fcd7a23c11035bc1cdc))
* Updated links in the README. ([`fc122cb`](https://github.com/nathanbuchar/electron-settings/commit/fc122cba44b1c47fd3050cfe6cf06510142cdf63))
* Removed the docs directory and Changelog, as these have moved to the Wiki. ([`fc122cb`](https://github.com/nathanbuchar/electron-settings/commit/fc122cba44b1c47fd3050cfe6cf06510142cdf63))
* Removed `clone` as a dependency. ([`e8b74cc`](https://github.com/nathanbuchar/electron-settings/commit/e8b74cc1c06f48f8912c9ca6214ab20a48f9ac0b))

v3.0.7 - Mar. 30, 2017
----------------------
* Fixed a problem that caused an error when attempting to sign an app using electron-settings with an Apple Developer ID certificate. Fixes [#68](https://github.com/nathanbuchar/electron-settings/issues/68) ([`f360b1a`](https://github.com/nathanbuchar/electron-settings/commit/f360b1ae63e85eab2e6c2ceb230493a96be6f21d))

v3.0.6 - Mar. 29, 2017
----------------------
* Added the `file()` method which returns the path to the where the settings file is or will be. ([`6239832`](https://github.com/nathanbuchar/electron-settings/commit/6239832c53f5796df7527e561065bcb8f426d437))

v3.0.5 - Mar. 29, 2017
----------------------
* Added parameter type checking to all public methods with useful error messages. ([`bfa9f48`](https://github.com/nathanbuchar/electron-settings/commit/bfa9f48a59400963bab49d9b2febcf07ebafbe1a))
* Added `opts` parameter to the `deleteAll()` method; Docs updated accordingly. ([`bfa9f48`](https://github.com/nathanbuchar/electron-settings/commit/bfa9f48a59400963bab49d9b2febcf07ebafbe1a))
* Updated internal handling and delegation of settings to be more abstract. ([`bfa9f48`](https://github.com/nathanbuchar/electron-settings/commit/bfa9f48a59400963bab49d9b2febcf07ebafbe1a))

v3.0.4 - Mar. 29, 2017
----------------------
* Remove `electron-prebuilt` as a dependency, as it has been deprecated in lieu of `electron`. ([`4c1df12`](https://github.com/nathanbuchar/electron-settings/commit/4c1df12a567192b4afe072f1178eea32a653e0c2))

v3.0.3 - Mar. 29, 2017
----------------------
* Updated source code and tests to be compliant with all ESlint rules. ([`9cee966`](https://github.com/nathanbuchar/electron-settings/commit/9cee9667cce71a914d8d0b3e52227fc1c27cb4af), [`75aad3d`](https://github.com/nathanbuchar/electron-settings/commit/75aad3d9c61c15db9088542d8a20251d6e2f4e6b))
* Removed Chai in lieu of Node's native `assert` module. ([`75aad3d`](https://github.com/nathanbuchar/electron-settings/commit/75aad3d9c61c15db9088542d8a20251d6e2f4e6b))

v3.0.2 - Mar. 28, 2017
----------------------
* Updated README and extracted API docs and FAQs into their own files. This is to encourage users on npm to visit GitHub as well as simplify the README as a whole. ([`7df95ee`](https://github.com/nathanbuchar/electron-settings/commit/7df95ee830ae932cadf72878e7d701e2ceab13ff))

v3.0.1 - Mar. 28, 2017
----------------------		
* Added support to dynamically choose the user data path before every read and write instead of caching it during instantiation. This is because it is possible to change this path programatically via `app.setPath('userData', destination)`. Fixes [#47](https://github.com/nathanbuchar/electron-settings/issues/47). ([`53115c7`](https://github.com/nathanbuchar/electron-settings/commit/53115c797e2caa882f79d52a00b597a9666bf8e2))
* Added `CHANGELOG.md` starting from v3.0.0. ([`ba09ec7`](https://github.com/nathanbuchar/electron-settings/commit/ba09ec74a8a237f8c2840d5dc6ccc8aa5205458a))

v3.0.0 - Mar. 28, 2017
----------------------		
* Initial v3 release.


<br/>
<br/>






[Wiki Home]: ../wiki