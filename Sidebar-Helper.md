## Sidebar helpers

Sidebar helpers is used to create the navigation in sidebars.

### Syntax
##### `sidebar(&block)`

Example: (`brand_url` is optimal)
```ruby
  <%= sidebar brand_url: root_path do %>
    <%= sidebar_item 'Posts', posts_path %>
    ...
  <% end %>
```


##### `sidebar_item(title, url|id)`

```ruby
<%= sidebar_item 'Posts', posts_path %>
```
would produce something like:


```html
<li>
	<a href="/posts">Posts</a>
</li>
```

The helper can also be used to create dropdowns in the sidebar. Pass a block.

```ruby
<%= sidebar_item 'User stuff', '#user-stuff' do %>
	<%= sidebar_item 'All users', users_path %>
	<%= sidebar_item 'Create user', new_user_path %>
<% end %>
```

...would produce something like:

```html
<li>
	<a href="#user-stuff" data-toggle="collapse">User stuff</a>
	<ul id="user-stuff" class="submenu collapse">
		<li><a href="/users">All users</a></li>
		<li><a href="/users/new">Create user</a></li>
	</ul>
</li>
```

*NOTE: when passing a block to the helper the second argument should be a unique id (#myid) instead of an url*