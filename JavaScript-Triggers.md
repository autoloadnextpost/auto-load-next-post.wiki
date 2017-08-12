As of version 1.4.8 the JavaScript of Auto Load Next Post has triggers that can be used.

> You will need some basic JS knowledge to do this.

## When viewing another post.
This is triggered when the viewer is reading another post.

```javascript
jQuery('body').trigger( 'alnp-post-changed', [ this_title, this_url, this_post_id, post_count, stop_reading ] );
```

[An example of using this trigger](https://github.com/seb86/Auto-Load-Next-Post/wiki/Use-other-analytics-to-track-page-views) would be to track analytics of your choosing if not Google Analytics.

## Override Post URL
This is triggered before the post is fetched. This is useful should you wish to change the url of the next post to load after X amount of posts.

```javascript
jQuery('body').trigger( 'alnp-post-url', [ post_count, post_url ] );
```

## Manipulate Post Data
Can be used to manipulate the post data. This is triggered before the post is appended.

```javascript
jQuery('body').trigger( 'alnp-post-data', [ post ] );
```

## Once a post has loaded.
Can be used to do anything once a post has loaded. For example set the variable "stop_reading" to "true" to stop further posts from loading after X amount of posts have loaded.

```javascript
jQuery('body').trigger( 'alnp-post-loaded', [ post_title.text(), post_url, post_ID, post_count ] );
```