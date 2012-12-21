Besides with an URL, you can also setup your database with a hash or a YAML file.

## Hash

```ruby
set :database, {adapter: "sqlite3", database: "foo.sqlite3", ...}
```

## File

If your database file is `config/database.yml`, then it will
automatically be picked up, and you don't need to set anything. Otherwise you
need to specify the path (can be relative):

```ruby
set :database_file, "path/to/database/file.yml"
```

In case you're setting `:app_file` manually, this line needs to be after
that (because it depends on `:app_file`).

You can normally namespace the YAML file into environments, like you would in
a Rails application. You can also embed ERB.
