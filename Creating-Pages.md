Pages are your prototypes. To create a page, make a new file with the `.bml.html` extension in the `projects` directory. Your file may look like this:

```md
---
title: Hotels overview
date: 2016-02-13
head: |
    <meta name="format-detection" content="telephone=no">
imports:
    - hotels.Location
    - hotels.Thumb
    - hotels.Snippet: 2015-12-25
---

<Block>Your page code in BML</Block>
```

The beginning of your file contains your page settings. These define which blocks to load and how to name your page. The settings contain the following fields:

- `title`. This is the title which will appear in the browser window head.
- `head`. You can put your meta and script tags here. 
- `date`. The loader will try to load block versions which were stable at the specified date. If there wasn't any block version at that date, it will load the `next` version.
- `imports`. This is the list of blocks to load. If you specify a version, it will override the `date` setting above.

Following the settings is the BML code of your page. To learn about BML, check out [Beast](https://github.com/kovchiy/beast). Beast is the library Depot uses for creating blocks and pages.