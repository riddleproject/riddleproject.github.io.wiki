Welcome to the Riddle Project site. This guide helps illustrate how to add information to the site, including blog posts and new story maps. It also explains the layout and functionality of the different pieces of the site.

# Introduction
riddleproject.github.io is powered by [Jekyll](https://jekyllrb.com/), which serves the site from this repository onto the web. Jekyll makes it simple to test and build up content for the Riddle Project and check if formatting agrees. Much of this documentation will match Jekyll's own documentation, so for performing tasks like setting up a local server and editing styles, using the Jekyll documentation in tandem with this wiki would be useful. This site is powered by the [Minima](https://github.com/jekyll/minima) theme, so reading about that theme would also be useful. There is significant documentation there that will help with any extra questions on maintaining the site.

Generally, to maintain this site, only a basic understanding of markup is necessary. Adding new blog posts is as simple as uploading a correctly formatted file, and adding new story maps is a matter of matching the syntax of existing story maps. The site is designed so that building it up is a matter of using the existing Jekyll templates alongside some simple use of markup.

# Adding new blog posts
All of the blog posts for this page are written in [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Markdown is incredibly simple to use--even this wiki is written in markdown. The link above references a quick guide to syntax. Essentially, markdown allows you to use plain text in order to define more complex formatting. For instance, adding an `*` around a word (like `*this*`) will make it *italics*. Checking out the source of the existing blog posts (by opening them in a text editor like [Sublime](https://www.sublimetext.com/)) will offer a good set of examples that show how the formatting works. 

Blog posts are formatted in a simple way: At the top of the document, add the metadata. Let's take [this post](https://riddleproject.github.io/announcements/2019/07/25/SSHRC-funding.html) as an example. Here, the header is written like this:

```
---
layout: post
title: "New SSHRC Funding for The Riddle Project"
categories: Announcements
author: " Jacquelyn Sundberg "
---

The Social Sciences and Humanities Research Council...
```

You can see that the "layout" is defined as a `post` (because this is a blog post), the title is written as normal, in quotes. Any categories for the post can be added, separated by commas. Here, the only category is `Announcements`. You can add new ones on the fly! The last piece of metadata is the author, again written in quotes. From there, just write out the blog post in markdown syntax. (If you want to get fancy, you can also write in HTML, so really anything is possible with this format. You can add images, links, colors, whatever!)

Once the post is written, save it in the file format "`YEAR-MONTH-DAY-SHORTTITLE.md`. In this example, the file name is `2019-07-25-SSHRC-funding.md`. You must save it in this format, otherwise the post won't be registered by the server, and won't appear online. The date will automatically be tagged in the article based on the filename.

Upload your newly saved markdown document to the `_posts` folder in the Github repository using either Github online, Github desktop, or by pushing the file directly from the command line.

The rest will be handled automatically: All of this metadata will be transformed and updated automatically in any place the blog post is referenced across the site. Same goes for the content, which will fill itself in.



