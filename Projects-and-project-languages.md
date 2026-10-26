# Projects

The SDK provides methods for listing and retrieving Lokalise Vantage projects.

## List projects

[API doc](https://developers.lokalise.com/reference/get_v1-teams-teamid-projects)

Use `projects` to retrieve projects belonging to a team:

```ruby
projects = client.projects('team-id')

projects.each do |project|
  puts "#{project.project_id}: #{project.name}"
end
```

Returns a `LokaliseVantage::Collections::Projects` collection containing `LokaliseVantage::Models::Project` objects.

You can also pass pagination parameters:

```ruby
projects = client.projects('team-id', limit: 20, after: 'cursor')
```

See [[Client#pagination]] for details.

## Retrieve a project

[API doc](https://developers.lokalise.com/reference/get_v1-projects-projectid)

Use `project` to retrieve a single project by its ID:

```ruby
project = client.project('project-id')

puts project.name
puts project.description
puts project.base_language['locale']
puts project.target_languages
puts project.translation_settings
```

Returns a `LokaliseVantage::Models::Project` object.

## List project languages

[API doc](https://developers.lokalise.com/reference/get_v1-projects-projectid-languages)

Use `project_languages` to retrieve all languages associated with a project:

```ruby
languages = client.project_languages('project-id')

languages.each do |language|
  puts "#{language.language_name} (#{language.locale})"
end

language = languages.first

puts language.language_id
puts language.locale
puts language.language_name
puts language.is_rtl
```

Returns a `LokaliseVantage::Collections::ProjectLanguages` collection containing `LokaliseVantage::Models::ProjectLanguage` objects.