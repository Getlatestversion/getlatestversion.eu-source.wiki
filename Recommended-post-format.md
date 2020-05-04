## Directory
Create a new directory for the post. Suggested  
`<author>/<year>/<post-title>/`

Create an `index.md` file with the content. If you have multiple translations, add the language code suffix, otherwise it English is assumed.

Images should be dropped in the same directory, e.g.
```
    post/giuliov/20/my-title/index.en.md
    post/giuliov/20/my-title/index.it.md
    post/giuliov/20/my-title/cover-myimage.jpg
    post/giuliov/20/my-title/myimage1.png
    post/giuliov/20/my-title/myimage2.jpg
```

The current theme do not support cover images. You can embed the image with the usual syntax. Recommend to add a `cover-` prefix in case we find/enhance the theme.

## Mandatory Front matter
```
title: "automatic from filename with hugo new"
date: "automatic with hugo new"
author: 'manual, insert your full name'
summary: 'hand written abstract'
categories: []
tags: []
keywords: []
```

`draft` not recommended, use a pull request to publish your work when it is ready

## Optional Front matter

