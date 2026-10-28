The SDK provides methods for working with tasks in Lokalise Vantage projects.

## List tasks

[API doc](https://developers.lokalise.com/reference/get_v1-teams-teamid-projects-projectid-tasks)

Use `tasks` to retrieve tasks belonging to a project:

```ruby
tasks = client.tasks('team-id', 'project-id')

tasks.each do |task|
  puts "#{task.public_id}: #{task.title} (#{task.status})"
end
```

Returns a `LokaliseVantage::Collections::Tasks` collection containing `LokaliseVantage::Models::Task` objects.

You can access individual task attributes:

```ruby
task = tasks.first

puts task.id
puts task.public_id
puts task.title
puts task.type
puts task.status
puts task.description
puts task.task_assignments
puts task.due_date
puts task.created_at
puts task.requested_by
```

The `task_assignments` attribute contains an array of hashes with assignment details, including assignees and progress:

```ruby
task.task_assignments.each do |assignment|
  puts assignment['languageId']
  puts assignment['progress']['completedWords']
  puts assignment['progress']['totalWords']
end
```

### Pagination and filtering

You can pass pagination and filtering parameters:

```ruby
tasks = client.tasks(
  'team-id',
  'project-id',
  limit: 20,
  after: 'cursor',
  'include-segments': true
)
```

Set `include-segments` to `true` to include segments associated with each assignment. By default, these arrays are empty.

```ruby
task.task_assignments.each do |assignment|
  assignment['segments'].each do |segment|
    puts "#{segment['id']}: #{segment['status']}"
  end
end
```

Other supported filters include `filter-ids` and `filter-item-ids`. Refer to the API documentation for their accepted values and limits.

See [[Client#pagination]] for more information about pagination.