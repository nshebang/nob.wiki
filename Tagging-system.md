These are some simple tutorials on how to use Nob's entry tagging system. 

# What are tags used for?
This is a question you need to answer yourself. If you don't know how enabling the tagging system on your blog would benefit you, you probably don't need it anyway. However, post tagging is usually used for things like classifying posts, adding search scripts, separating posts, SEO stuff and so on.

# How can I use tags for my entries?
By default, your entries won't have any tags associated to them, nor will tags be rendered in the HTML static files of your blog. In order to use the tagging system, you need to explicitly add some tags to any of your blog entries and make some changes to your templates so the tag list is rendered by Nob on build time.

# [Tutorial 1] How to enable the tagging system

Open your favorite text editor, and edit the metadata of the entry you want to add tags to. Then just add a `TAGS` field and type any tags you want **separated by commas and no new lines whatsoever**. For example:

```
---
TITLE: Entry title
DATE: XX-XX-XXXX
DATE RFC2822: Sun, XX Jan 20XX XX:XX:XX +0000
DRAFT: false
TAGS: cooking, travel, food
---
```

Adding tags to an entry will enable tags for that specific entry, however, they won't be magically rendered to its HTML page. You need to edit the template page of your blog posts to make Nob render the tags on build time:

```
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>{{.title}}</title>
</head>
<body>
  <h1>{{.title}}</h1>
  <hr>
  <p>
    <small>{{.date}}</small>
  </p>
  {{.content}}
  <p>
  <!-- The .tags variable is a collection of HTML <span class="nob-tag"> elements that represent your tags -->
  <!-- By default, this variable is not rendered. You need to add it to the HTML code -->
  <small>{{.tags}}</small> 
  </p>
  <hr>
  <small>- <a href="index.html">home</a> -</small>
</body>
</html>
```

# [Tutorial 2] How to implement post categories using the tagging system and javascript

to do

# [Tutorial 3] Styling the tags

to do

