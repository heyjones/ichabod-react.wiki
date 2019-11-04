The WordPress Template Hierarchy is great. It's tied to the type of data that you're rendering, so it's very clear how to structure your theme. I want to keep our React templating as close s possible, so what will we need to know? Since the Ichabod theme essentially returns the global $wp_query object as json, we should be able to get everything from that.

https://github.com/WordPress/WordPress/blob/master/wp-includes/template-loader.php#L47

Here are all of the conditions listed in core. For some reason, is_front_page is missing in wp_query, so we'll need to append that in our response.

is_embed = embed.js
is_404 = 404.js
is_search = search.js
is_front_page = front-page.js
is_home = home.js
is_privacy_policy = privacy-policy.js
is_post_type_archive = archive-[post-type].js, archive.js
is_tax = tax.js
is_attachment = attachment.js
is_single = single.js
is_page = page-[slug].js, page.js
is_singular = singular-[post-type].js, singular.js
is_category = category.js
is_tag = tag.js
is_author = author.js
is_date = date.js
is_archive = archive.js

(This needs a lot of work, I know.)