As of version **1.3.2** of the plugin, a default template file is loaded if your theme does not have one already provided.

You will be given a notification explaining that you need to declare support for the plugin in order for it to fully work. This will bring you to this page.

![Declare Theme Support](https://raw.githubusercontent.com/seb86/Auto-Load-Next-Post/screenshot-2.png)

Simply add this line to your **functions.php** file.

```add_theme_support('auto-load-next-post');```

This will remove the admin notification and tell the plugin that your theme is ready.

Should you wish to make a modification to your _content-partial.php_ file. Simply copy the file from the templates folder in the plugin directory and paste it in your theme directory under a new folder called `auto-load-next-post`. The plugin will then load the _content-partial.php_ file from your theme.

***

Plugin Directory: ```auto-load-next-post/template/content-partial.php```

Theme Directory example: ```your-theme/auto-load-next-post/content-partial.php```

***

When making the modifications to your template file, make sure it follows how your theme loads the content. See the two theme examples below to get an idea of what needs to be done.

[Twenty Fifteen Support](https://github.com/seb86/Auto-Load-Next-Post-Twenty-Fifteen-Support) is an example on how to apply support for the Twenty Fifteen theme.

[Make Support](https://github.com/seb86/Auto-Load-Next-Post-Make-Support) is an example on how to apply support for the Make theme. This works also with Make Pro.
