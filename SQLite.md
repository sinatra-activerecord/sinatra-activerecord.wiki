# SQLite

If you don't want your SQLite database to be in the root directory, you
can specify the path to the database. For example, if you want your database
`development.db` to be in the `db/` folder, you should specify it like
this:

```ruby
set :database, 'sqlite:///db/development.db'
```

Notice the extra backslash (3 slashes after `sqlite:` instead of 2). That's what this wiki page is for, to warn
you about that backslash.

Note that you have to create the folder for the database before
running your app, otherwise the connection to the database won't succeed.
