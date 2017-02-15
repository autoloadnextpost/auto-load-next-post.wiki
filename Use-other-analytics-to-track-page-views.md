Using the JavaScript snippet below you can track page views with your own analytics.

````JavaScript
jQuery('body').on( 'alnp-post-changed', function( e, post_title, post_url, post_id ) {
	/**
	 * e.g. Tracking with Google Analytics.
	 *
	 * You do not need to do it for Google Analytics as it is already in the plugin
	 * but you can place others here in replacement.
	 *
	 * You can use the following variables to track a post: post_url, post_title and post_id
	 */
	ga( 'send', 'pageview', post_url );
});
```