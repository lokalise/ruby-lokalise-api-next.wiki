## List content units

[API doc](https://developers.lokalise.com/reference/get_v1-projects-projectid-items-itemid-content-units-1)

Use `content_units` to retrieve content units belonging to a specific project item:

```ruby
units = client.content_units('project-id', 'item-id')

units.each do |unit|
  puts "#{unit.id}: #{unit.key}"
end
```

Returns a `LokaliseVantage::Collections::ContentUnits` collection containing `LokaliseVantage::Models::ContentUnit` objects.

You can access individual content unit attributes:

```ruby
unit = units.first

puts unit.id
puts unit.project_id
puts unit.type
puts unit.key
puts unit.position
puts unit.source_segments_count
```

You can also pass pagination and filtering parameters:

```ruby
units = client.content_units(
  'project-id',
  'item-id',
  limit: 20,
  after: 'cursor',
  'filter-keys': 'welcome.title'
)
```