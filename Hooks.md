As of version **1.4.1** of the plugin, I have added hooks to the default template file that can be used for anything.

## Action Hooks

### The Loop

Use this to display content before the loop.

```do_action( 'alnp_load_before_loop' );```

Use this to display content after the loop.

```do_action( 'alnp_load_after_loop' );```

### The Content

Use this to display content before the content.

```do_action( 'alnp_load_before_content' );```

Use this to display content before the content. This one is specific to the post format of the loading post.

```do_action( 'alnp_load_before_content_type_' . $post_format );```

Use this to display content after the content.

```do_action( 'alnp_load_after_content' );```

Use this to display content after the content. This one is specific to the post format of the loading post.

```do_action( 'alnp_load_after_content_type_' . $post_format );```
