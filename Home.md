This wiki is a place to share snippets that enhance the usability of the vim - IPython integration, but aren't so general that they are part of the binding.


Selecting all
-------------

```js
require(['nbextensions/vim_binding/vim_binding'], function() {
   CodeMirror.Vim.map("<C-a>", "ggVG", "normal");
});
````

Adding custom actions
--------------------

```js
require(['nbextensions/vim_binding/vim_binding'], function() {
  // a
  CodeMirror.Vim.defineAction("hello", function(){console.log("hello")});
  // 'a' is the key you map the action to
  CodeMirror.Vim.mapCommand("a", "action", "hello", {}, {context: "normal"}); 
});
```

Calling a Jupyter shortcut
--------------------------

```js
require(['base/js/namespace'], function(ns) {
    ns.keyboard_manager.actions.call('jupyter-notebook:run-cell-and-insert-below');
});
```

Powerful resources
-------------------

- [CodeMirror Vim API](http://codemirror.net/doc/manual.html#vimapi)
- [Available Jupyter actions](https://github.com/jupyter/notebook/blob/master/notebook/static/notebook/js/actions.js)
- [Default Jupyter shortcuts](https://github.com/jupyter/notebook/blob/master/notebook/static/notebook/js/keyboardmanager.js)