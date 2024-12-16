The command that is used to create new blog entries is `nob new [<title>]`
It is highly recommended to enter a title for the new entry. Example: `nob new "This is an example"`
Please keep in mind that for titles that contain spaces double quotes are __absolutely required__ for the title to be properly parsed by nob. If you need to use double quotes in the title, use `\"`. Example: `nob new "This is an \"example\""`

# Important
Please note that `nob new` creates ___Markdown drafts___ and not HTML static files. This means your entries are not immediately posted after you create them. You need (re)__build__ the site HTML files using `nob build` to apply any changes you make to your blog entries or static files (HTML, CSS, XML, JS, etc)

# The default text editor
Nob will use the text editor indicated by the environment variable `$EDITOR` to open your new entries. In case this variable is not set, the default text editor nob will use to open new entry drafts is [nano](https://www.nano-editor.org/).

# Editing your entries
Entry drafts are stored in `<your blog root>/nob/drafts`. If you want to edit an entry, just open its draft (`nob/drafts/<title>.md`) using your preferred text editor, save it once you've finished, and rebuild the blog.

# Markdown
In case it is not clear yet, nob supports [Markdown](https://www.markdownguide.org/).