If you have installed the plugin for the first time then you may have seen this notification explaining that you need to declare support for the plugin in order for it to fully work.

![Declare Theme Support](https://github.com/seb86/Auto-Load-Next-Post/blob/master/screenshot-2.png)

The first step in supporting your theme is to declare support for the plugin simply by adding this line to your **functions.php** file.

```php
add_theme_support('auto-load-next-post');
```

Once you have done that then you are ready to proceed in completing setting up the plugin if any further actions are required.

## How to customize your own template.

Should you need or wish to make a modification to your **content-partial.php** file. Simply copy the file from the **templates** folder in the plugin directory and paste it in your theme directory under a new folder called **auto-load-next-post**. The plugin will then load the **content-partial.php** file from your theme.

__Plugin Directory:__

`auto-load-next-post/template/content-partial.php`

__Theme Directory:__

`your-theme/auto-load-next-post/content-partial.php`

When making the modifications to your template file, make sure it follows how your theme loads the content for a single post. Works the same for child-themes too.

Here is an example adding support for the theme [Make](https://github.com/seb86/Auto-Load-Next-Post-Make-Support). This works also with Make Pro.
