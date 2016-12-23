## PageHeader Helper

Page Header helpers is used to create page headers

### Syntax
##### `page_header(title, args*, &block)`

```ruby
 <%= page_header 'h1 Title' %>
```
This will create:

```html
<div class="row page-header">
  <div class="col-xs-12">
    <h1>h1 Title</h1>
  </div>
</div>
```

###### Optional parameters

**class**: override the `col-xs-12` class with input (string)

**breadcrumbs**: create breadcrumbs from array (array)

Example 
```erb 
<%= page_header 'Listing Posts', breadcrumbs: [link_to('This', root_path), 'is', 'an', 'example'] %>
```

**breadcrumbs_position**: select where breadcrumbs should be generated (`'top'`|`'bottom'`) (default: `'top'`)

**&block**: Method takes a block that will be append after the (default) `col-xs-12` div.

Example usage:
```erb
<%= page_header 'Listing Posts' class: 'col-xs-3' do %>
  <div class="col-xs-9">
    <h2>What</h2>
  </div>
<% end %>
```
