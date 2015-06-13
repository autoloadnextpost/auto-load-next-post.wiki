Installing "Auto Load Next Post" can be done either by searching for "Auto Load Next Post" via the "Plugins > Add New" screen in your WordPress dashboard, or by using the following steps:

1. Download the plugin via WordPress.org or from this GitHub repository.
2. Upload the ZIP file through the 'Plugins > Add New > Upload' screen in your WordPress dashboard.
3. Activate the plugin through the 'Plugins' menu in WordPress.
4. Go to the plugin settings page 'Settings > Auto Load Next Post'.
5. Enter each of the containers specified in the theme you are using and press "Save".

![](https://raw.githubusercontent.com/seb86/Auto-Load-Next-Post/master/screenshot-1.png)

### The Settings

If the theme you are using is written well and follows WordPress Standards then you will most likely not need to change the default settings but I would check none the less.

Each variable is selected either by an ID or class.
 * An ID would be a hash '#' followed by the name of the variable.
 * A Class would be a dot '.' followed by the name of the variable.

**Restrict Post Types** - This enables you to select the post types you wish to apply auto loading content as you scroll down the page.
* Default Setting: post

**Content Container** - This is the main content wrapper, not the whole site wrapper or the side bar wrapper. Just the content wrapper. The container to which the main content goes in.
* Default Setting: .site-main

**Post Title Selector** - This is the title of the post.
* Default Setting: h1.entry-title

**Post Navigation Container** - This is the post navigation for previous and next posts.
* Default Setting: nav.post-navigation

**Comments Container** - This is the comment box container.
* Default Setting: div#comments

**Remove Comments** - If enabled, comments at the end of the post are not loaded.
* Default Setting: Checked

**Update Google Analytics** - This enables you to track the posts that are loaded as the user scrolls down the page.
* Default Setting: Unchecked

**Remova all data on uninstall?** -- If enabled will delete all of this plugin settings.
* Default Setting: Unchecked