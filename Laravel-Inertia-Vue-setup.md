# Install laravel
* Laravel new "NAME OF YOUR PROJECT"

once done installing the laravel. install the inertia (server side)
* composer require inertiajs/inertia-laravel
* make a new blade template and name it ## app.blade.php and paste this line of code
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
    @vite('resources/js/app.js')
    @inertiaHead
  </head>
  <body>
    @inertia
  </body>
</html>
```
* next is create this middleware: **php artisan inertia:middleware** 
* _once done, go to the App/Http/Kernel.php_ inside there find the middleware group. 
* in the 'web' paste this class: \App\Http\Middleware\HandleInertiaRequests::class,

# Install the inertia on client side
* first install the vuejs using **npm install vue@latest**
* install inertiajs on the vue js **npm install @inertiajs/vue3**
* on the folder **resources/js** there is an **app.js** file. paste this code:

```Javascript
import { createApp, h } from 'vue'
import { createInertiaApp } from '@inertiajs/vue3'

createInertiaApp({
  resolve: name => {
    const pages = import.meta.glob('./Pages/**/*.vue', { eager: true })
    return pages[`./Pages/${name}.vue`]
  },
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .mount(el)
  },
})`
```

* run **npm install** to install the resources needed for vite.
* next, install this plugin **npm i @vitejs/plugin-vue**
* finally, paste this code in the **vite.config.js** file
```javascript
import { defineConfig } from "vite";
import laravel from "laravel-vite-plugin";
import vue from "@vitejs/plugin-vue";

export default defineConfig({
    plugins: [
        vue(),
        laravel({
            input: ["resources/css/app.css", "resources/js/app.js"],
            refresh: true,
        }),
    ],
});
```