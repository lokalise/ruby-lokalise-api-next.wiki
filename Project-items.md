## List project items

[API doc](https://developers.lokalise.com/reference/get_v1-projects-projectid-items-1)

Use `project_items` to retrieve items belonging to a project:

```ruby
items = client.project_items('project-id')

items.each do |item|
  puts "#{item.id}: #{item.name}"
end
```

Returns a `LokaliseVantage::Collections::ProjectItems` collection containing `LokaliseVantage::Models::ProjectItem` objects.

You can access individual item attributes:

```ruby
item = items.first

puts item.id
puts item.project_id
puts item.name
puts item.created_at
puts item.updated_at
```

You can also pass pagination parameters:

```ruby
items = client.project_items('project-id', limit: 20, after: 'your_cursor')
```