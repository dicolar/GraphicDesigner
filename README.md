GraphicDesigner
===============

> **This project is archived.** It was actively developed from August 2015 to August 2016 and stopped at `0.1.0-beta`.
> The code stays here as it was, read-only. The story behind it, and what I would do differently today, is in
> [RETROSPECTIVE.md](RETROSPECTIVE.md) (in Chinese).

A browser-based graphic designer built on **ExtJS 4.2 + jQuery + Raphael**: an online Visio-like editor that could also
serve as a workflow template designer or a form designer ("design draft -> real form").

[Online Demo](http://dicolar.github.io/GraphicDesigner/demos/overview.html)

![overview](overview.png)

What it does
------------

- Canvas with shapes (rect, circle, image, pool / horizontal pool), drag, resize, auto-dock alignment
- Orthogonal linkers between shapes, with adjustable segments and re-draggable arrows
- Multi-selection, cut / copy / paste, keyboard shortcuts, context menu
- Style toolbar and attribute inspectors (frame info, canvas info)
- Form designer demo: a design draft translated into a working ExtJS form

![form translation](form-translation.png)
![form example](form-example.png)
![form render page](form-render-page.png)

Design: a world of delegates
----------------------------

Every behavior of a view is a **delegate**, a small plugin wired onto the view:

```js
Ext.define('GraphicDesigner.ViewDelegate', {
	getEventListeners : Ext.emptyFn, // return {dragstart: fn, selected: fn, ...}
	buildDelegate : Ext.emptyFn,
	wireView : function(view) { /* build, then bind listeners to the view */ }
});
```

A view ships with ten of them (resize, drag, link, rotate, label, key, dock, frame tip, context menu, inspector),
and any config named `xxxDelegate` is instantiated automatically by its xtype. To give a shape a new behavior, you
write a delegate and wire it in, without touching the view itself.

The linker
----------

`src/delegates/LinkDelegate.js` routes orthogonal connectors. After trying a grid-based A* path search, I replaced it
with hand-written routing for **16 cases**: 4 source port directions x 4 target port directions, each split further by
the relative position of the two shapes. The details are in the retrospective.

Layout
------

```
src/              core, canvas, selection model, toolbar, views
src/delegates/    view behaviors (link, dock, resize, label ...)
src/inspectors/   attribute panels
dist/             concatenated / minified build (Grunt)
demos/            online demo
lib/              ExtJS 4.2, jQuery, Raphael
```

Thanks to [yajine](https://github.com/yajine) for the text position fix (#1), and to everyone who starred or forked
this project.
