# Searching for old queries in psql

The official (and always popular) psql terminal client for Postgres is packed with interesting features, but one I wasn't aware of until recently stems from its use of the Readline library (as commonly used by UNIX-based utilities, shells, etc.)

Readline brings a lot of useful text editing features to psql out of the box including tab completion (try it while typing queries, it works really well) and pressing Ctrl+W to delete the entire last word typed.

You also get access to history (usually stored in a .psql_history file in the home directory of the user running Postgres) where you can press ↑ or ↓ and navigate through the commands and queries you've recently entered, but did you know you can search the history on the fly?

Let's say you have a session like this:

```
INSERT INTO people (name, age) VALUES ('Jim', 74);
SELECT * FROM people WHERE age > 18;
SELECT * FROM people ORDER BY name ASC LIMIT 1;
```

If you now press Ctrl+R and type SEL, you'll see the previous query appear again, as it ready to be autocompleted. If you keep typing, you can scope the search further or press Ctrl+C to break out of the search feature.

If you find a query using your search but it's not the right query, then if you press Ctrl+R again, it will cycle through other matches. So if you press Ctrl+R and type SEL and then keep pressing Ctrl+R it will cycle through other SELECT queries you have made that are stored in the history.

# Table of psql commands

![psql Commands](https://github.com/paulghaddad/dotfiles/blob/master/images/databases/psql_commands.png)