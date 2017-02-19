If your WordPress theme follows the code standards, is clean and has a post navigation on single posts then you already have the requirements needed to setup the plugin.

### Finding the Theme Selectors

> You will need some basic HTML and CSS knowledge to do this. If you don't know any, we do provide a [setup service](https://autoloadnextpost.com/product/setup-support/).

All you need to do is view any single post and open the browsers developer tools **(F12)** to find the theme selectors required and enter them into the plugin settings page **Settings > Auto Load Next Post**.

Enter each of the containers specified to your theme and press "Save Changes".

You may find that the default settings that are already set match with your theme meaning you are already one step closer to increasing your page views.

### Loading Content

The next step is to check that posts load one by one as you reach the bottom of a post. If true then you are ready.

If you only see post titles loading one after the other then you may need to either filter the [template location](https://github.com/seb86/Auto-Load-Next-Post/wiki/Supporting-your-theme#example) to load the themes single post content template or customize your own [Auto Load Next Post template file](https://github.com/seb86/Auto-Load-Next-Post/wiki/Supporting-your-theme#how-to-customize-your-own-template).

## The Settings Page

![General Plugin Settings](https://raw.githubusercontent.com/seb86/Auto-Load-Next-Post/master/screenshot-1.png)

### The Settings

Each variable is selected either by an ID or class.
 * An ID would be a hash '#' followed by the name of the variable.
 * A Class would be a dot '.' followed by the name of the variable.

**Content Container** - This is the main content wrapper, not the whole site wrapper or the sidebar wrapper. Just the content wrapper. The container to which the main content goes in.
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

**Remove all data on uninstall?** -- If enabled will delete all of this plugin settings.
* Default Setting: Unchecked
