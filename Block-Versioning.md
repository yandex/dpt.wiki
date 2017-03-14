# Block versioning

Every block you use has a version. A version may be *stable* or *experimental*. Stable versions are meant to be sent to production, and by default, most designers in your team should use the stable versions of your blocks. Experimental versions are those still being tinkered on.

A block may have a directory structure like this:

```
Button/
    2016-10-25/
    2016-11-14/
    2017-01-20/
    next/
    thick-border/
```

Here, there are three stable versions and two experimental ones.

## Stable versions

Stable versions are named after the dates they were stabilized on.

Why dates? This is uncommon in the software world, where most things have versions like 2.1.0. The nowadays popular versioning strategy using numbers is called *semantic versioning*, and we found it inapplicable to UI design. When you change the color of links, does it break some APIs? Does it provide new APIs? Is it a patch level change? You can't assign some semantic numbers to such changes, and also these numbers are hard to link to anything or remember. Thus, dates.

An important aspect of dating your versions is that you can tell Depot to load a page the way it was meant to work on a certain date.