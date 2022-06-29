**Calendar** is a [BEdita 4](https://www.bedita.com/) plugin designed render and filter calendar views.

## Usage

You can install the plugin using [Composer](https://getcomposer.org).

The recommended way to install Composer packages is:

```sh
$ composer require chialab/calendar
```

Then, you have to load it as plugin in your Cake application:

**src/Application.php**
```php
$this->addPlugin('Chialab/Calendar');
```

This plugin is also a JavaScript module that can be used for filtering forms. Add it to the `workspaces` list in the root `package.json`:

```json
{
  "name": "my-app",
  "workspaces": [
    "plugins/*",
    "vendor/chialab/calendar"
  ]
}
```

Then, run `npm install` or `yarn install` to install its dependencies.

Now, the module is linked in the `node_modules` folder and can be imported in your JavaScript application:

**app.js**
```js
import '@chialab/calendar';
```

---

Please read the [Wiki](https://github.com/chialab/bedita-calendar/wiki) to correctly setup the application.