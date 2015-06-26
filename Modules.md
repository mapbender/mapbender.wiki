# Mapbender modules

This page describes what you need to know about Mapbender modules, including how to include one in your own application and how to write a new one. The [MapbenderAboutBundle](https://github.com/mapbender/mapbender-about) is used to walk through the required steps.

In order to better follow the instructions on this page, it's recommended to open up the Github page of this bundle in another browser tab/window and familiarize yourself with its file/directory structure.

You can also have a look at the [MapbenderOL3Bundle](https://github.com/mapbender/mapbender-map-ol3), it's currently very simplistic and might also serve as a good template.

## What's a Mapbender module?

A Mapbender module is a composer package that provides a Symfony2 bundle and one or more Mapbender elements and/or templates.

In order for a module to be loaded through composer, you can simply put your code into a git repository.

### Loading a module in Mapbender

If your code is in a git repository, update your `composer.json` and the file `app/config/bundles.yml`:

* add to your `repositories` section: `{ "type": "git", "url": "https://github.com/mapbender/mapbender-about.git" }`
* add to your `require` section: `"mapbender/about": "1.x"`
* to the `bundles.yml` add a line with your bundle class name, like `Mapbender\AboutBundle\MapbenderAboutBundle`

Have a look at the `MapbenderAboutBundle`'s `composer.json` and note that the `require`d name is the same as the one in the `composer.json`.

### Versioning of modules

It is recommended to use proper module versioning. I propose changing major versions if changes are incompatible, and minor versions for bugfixes (more finegrained version control is possible but probably not needed for module versions). Composer can also handle feature branches, specify them as `dev-feature/myfeature`.

### Bootstrapping a new module

First, create a new git repository. On top level, add a `composer.json`:

    {
        "name": "mapbender/about",
        "description": "Mapbender About element",
        "keywords": ["mapbender", "about"],
        "type": "library",
        "license": "MIT",
        "authors": [
            {
                "name": "Christian Wygoda"
            }
        ],
        "require": {
            "php": ">=5.3.0"
        },
        "config": {
            "bin-dir": "bin"
        },
        "autoload": {
            "psr-0": {
                "Mapbender\\AboutBundle": "src/"
            }
        }
    }

Make sure you adapt the interesting parts, like the `name`, `description`, `keywords`, `license`, `author` and under `autoload` the bundle directory.

You can also define your own dependencies, if you have any. See the official composer documentation for details.

### Module directory layout (recommended)

It is recommended to add a top level `src` directory right next to your `composer.json`. From there, just use an organization name (like `Mapbender` for official modules) and a bundle name (like `AboutBundle` for our demonstration module).

From there, just follow the standard Symfony2 directory structure.

### The bundle class

Extend the class `Mapbender\CoreBundle\Component\MapbenderBundle`. For now, the important methods are `getTemplates` and `getElements`. Both methods should return an array, each containing the fully qualified class names for your templates or elements which your module provides. In our case, `getTemplates` returns an empty array, `getElements` returns an array with `Mapbender\AboutBundle\Element\AboutDialog` as its sole entry.

### The element class

(note to self: this should be externalized to its own page)

Your element classes should extend `Mapbender\CoreBundle\Component\Element`.

Just have a look at the `AboutDialog` class for details, or use it as a template. Here's a quick rundown of the most important methods:

* the `static` function `listAssets`: must return an array with keys `js`, `css` and optionally `trans`
* `js`: returns an array of your Javascript files, including those of Javascript libraries you need. The about module shows you how to reference Javascript files from other bundles as well as self written ones (reference other bundles using `@OrgaSomeBundle/Resources/public/file.js`, use `myfile.js` to refer to files within your own `Resources/public` folder)
* `css`: same as `js`, just for css files. You can also use scss files, which are compiled automatically.
* `trans`: may contain json twig templates for client side translations
* the function `getWidgetName` must return the JQuery-UI widget name that you want to load. In our case, that's `mapbender.mbAboutDialog`. It will be instantiated automatically.
* the function `render` must render an HTML element with `id` set to the ID returned by `getId`. Typically, this will be the primary key of the corresponding entry in the DB or the YAML-key in the `mapbender.yml`. Convention is to have a twig template for each element, where the id is inserted automatically.
* the function `httpAction` can be used for AJAX calls that your element needs. In the example, the dialog content is fetched by AJAX, using the `content` action.

### The JQuery-UI widget

Each PHP element instance must correspond to a JQuery-UI widget on client side. Using JQuery-UI widgets makes sure you can have multiple instances of the same element with differing configurations, each being coupled with the markup that is generated by twig on server side. Don't be confused, you don't need to write JQuery-UI like user interfaces, we only use the widget factory for encapsulation.

### The twig template

In many cases, you can use something as simple as an empty, hidden `div` element for markup, if you prefer to do things client side or have no need for specific markup. Just a few things to consider:

* make sure the element has `id` set to the configured ID
* the template is a good place to pre-render static markup which is frequently used, that way, you can avoid AJAX calls later

## What's all the other stuff in the element?

There are a couple of more things to consider when writing elements, such as how they can be configured nicely in the Mapbender backend, how translations work etc. You can ignore most of that in order to get started. For an even simpler bundle, have a look at the [MapbenderOL3Bundle](https://github.com/mapbender/mapbender-map-ol3).

## A bit of advice

A good place to start is just cloning the about bundle and playing around with it a bit. If you need more information, the [Mapbender homepage](http://mapbender3.org/) is a good place to start.
