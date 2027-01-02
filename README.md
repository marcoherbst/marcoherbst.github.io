# Marco Herbst's website

The source for my personal website and blog: **[marcoherbst.com](https://marcoherbst.com)**

The home page (`index.html`) is a short letter, followed by pictures listed in `_data/things.yml`. Behind it are a few posts on things I've found, remade or worked on: a chart of world cultural history, the UN Declaration of Human Rights, a sign from the Berlin border and the Malaria Museum.

The site is built with [Jekyll](https://jekyllrb.com), based on the [Jekyll Now](https://github.com/barryclark/jekyll-now) template, and hosted on GitHub Pages.

## Adding a post

A new post does not show on the home page until you add it to `_data/things.yml`, with a picture in `images/home/`.

To create a new post, follow these steps:

#### 1. Create new file inside _posts folder with any name you want as long as it ends with .md (in order to assign it the file type)
#### 2. Write the following:
```
---
layout: post
title: Place your new post title here
---
```
#### 3. Write any content you want. Use markdown language. If you don't know how to use it, it's a really simple language, click [here](https://guides.github.com/features/mastering-markdown/) to learn about it.
