The directory for your migrations defaults to `db/migrate`. You can change this
easily:

```ruby
ActiveRecord::Migrator.migrations_paths = ["another/directory"]
```

It's maybe best to put this in your `Rakefile` (after requiring your application).
