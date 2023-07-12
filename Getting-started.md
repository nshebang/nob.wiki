# Before you get started
You need to store a local copy of your website, and upload your blog files every time you make changes to your blog posts, CSS stylesheet, templates or any other static files of your website. If you haven't downloaded your website files to your computer, you should sign in to your Neocities account and go to Edit Site → Page bottom → Download entire site. Then, just extract your site files and place them somewhere on your computer (for example, your `$HOME` directory or `~/` if you are using Linux)

It is also highly recommended to install [Neocities CLI](https://neocities.org/cli). It is a very useful tool to quickly upload your site files from the command line, instead of having to use the web interface. Nob is Neocities CLI-friendly.

# Creating a blog
First, you need to enter your site directory. For example, if your site files are in `~/web/my-neocities-website`, run `cd ~/web/my-neocities-website`

Once you entered the directory, run the following command to create a new blog:

`nob create <blog directory name>`

Examples:

`nob create my-blog`

`nob create blog`

`nob create "dream-diary"`

# File structure
Once you've created a new blog, the following file structure will be generated:

```
📁 <your website root directory>
|_ 📁 <your blog directory>
   |_ 📁 nob
      |_ 📁 drafts
      |_ 📁 templates
         |_ 📄 index.html
         |_ 📄 post.html
         |_ 📄 rss.xml
         |_ 📄 my_blog_link.txt
```

## Ok, but what are these files for?
* **nob/**: This directory contains your entry Markdown drafts, templates and other stuff nob needs to work properly.
* **nob/drafts/**: Markdown drafts you can edit to update your blog entries.
* **nob/templates/**: Templates of your blog static files

## Templates
* **index.html**: The index of your blog, it contains a HTML list (`<ul>`, `{{.entries}}`) of your blog posts, sorted by date.
* **post.html**: This template will be used to generate the HTML pages of your blog posts. Every time you run `nob build` several copies of this file are generated in `<your blog folder>/` and they are filled with your entries' contents.
* **rss.xml**: The template of your blog RSS feed.
* **my_blog_link.txt**: The URL of your blog. Example: https://mysite.neocities.org/blog or https://myblog.neocities.org