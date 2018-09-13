# Common commands

```
# Generate a revision
alembic revision -m 'Revision message'

# Upgrading
alembic upgrade head
alembic upgrade ae10
alembic upgrade +2
alembic upgrade ae10+2

# Downgrading
# go all the way back
alembic downgrade base 
alembic downgrade -1

# Getting information
alembic current
alembic history --verbose
# there are various ways of viewing history by ranges
alembic history -r1975ea:ae1027 
```