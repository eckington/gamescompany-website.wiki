The `.tmpl` file in my project is just an HTML file, but with templating. Currently, it only supports variable rendering, no functions are provided. But you can, if needed, go into the source code and change something to the `listRender` function. That works too!

```html
<!-- Example TMPL file -->
<h1>{{siteName}}</h1>
```

```js
// Example render call
let data = {
  siteName: 'Hello world!'
}
render(template, data);
```

```html
<!-- Rendered HTML -->
<h1>Hello world!</h1>
```