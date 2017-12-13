## Declare Support for Auto Load Next Post

If you have installed the plugin for the first time then you may have seen this notification explaining that you need to declare support for the plugin in order for it to fully work.

![Declare Theme Support](https://github.com/seb86/Auto-Load-Next-Post/blob/master/screenshot-2.png)

The first step in supporting Auto Load Next Post is to declare support simply by adding this to your **functions.php** file.

```php
function alnp_support() {
  add_theme_support('auto-load-next-post');
}
add_action( 'after_setup_theme', 'alnp_support' );
```

Once you have done that then you are ready to proceed to complete the setup (if any further actions are required).

## How to customize your own template.

While this may not be necessary for your theme, overriding the template allows you to personalize it to your needs.

Simply copy the file **templates/content-partial.php** in the plugin directory and paste it in your theme directory under a new folder called **auto-load-next-post/content-partial.php**. Auto Load Next Post will then load the template from your theme instead.

__Plugin Directory:__

`/wp-content/plugins/auto-load-next-post/template/content-partial.php`

__Theme Directory:__

`/wp-content/themes/your-theme/auto-load-next-post/content-partial.php`

When making the modifications to your template file, make sure it follows how your theme loads the content for a single post.

> Works the same for child-themes too.

#### Set Location of Templates
To further support your theme you can filter the location of your templates. This is only needed to allow Auto Load Next Post find where the template for a content file is located if not in the parent directory of the theme. So only use the filter if you need to.

Here is an example of how to filter the location.

```php
function my_template_location() {
  return 'template-parts/post/';
}
add_filter('alnp_template_location', 'my_template_location');
```

You only need to enter the folder location within the theme you are supporting nothing more.

## Post Navigation
This plays an important part for Auto Load Next Post in order for it to work.

If the theme does not have a post navigation on a single post at the end of the article then you need to add a post navigation to the single post. Follow the [Next and Previous Links](https://codex.wordpress.org/Next_and_Previous_Links) guide and your theme will be one step closer to being ready for Auto Load Next Post.

If your theme does have a post navigation and you have everything setup but Auto Load Next Post is still unable to load a post then it may be because the post navigation is missing an attribute assigned to the previous post link.

One way to apply the missing attribute is via JavaScript. See [code snippet](https://github.com/AutoLoadNextPost/alnp-code-snippet-library/blob/master/snippets/alnp-add-post-navigation-rel.js).

### I'm seeing two post navigations.

This can depend on theme your using but if you are developing a theme yourself then it would be because of where you placed the post navigation for a single post. Auto Load Next Post also places a compatible post navigation for you and would look just like a link.

To remove it, all you have to do is use the remove action hook below.

### Only one post loads after the initial post, why?

This is because your post navigation selector does not match. You may have set the post navigation selector for your theme correctly but the template is not loading the themes post navigation but instead, the compatible post navigation is loading.

You will need to make the post navigation match from your theme so Auto Load Next Post recognizes it.

First, you will need to remove the compatible post navigation and then hook in your themes post navigation in place.

### Remove Compatible Post Navigation

```php
remove_action('alnp_load_after_content', 'auto_load_next_post_navigation', 1, 10);
```
