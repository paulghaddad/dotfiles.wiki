* [chmod](#chmod)
* [join](#join)
* [make](#make)
* [Pipes](#pipes)
* [Redirection](#redirection)
* [screen](#screen)
* [sort](#sort)
* [tr](#tr)
* [uniq](#uniq)

***

# chmod

Change the file mode:

```
Mark as executable:

chmod +x spell
```

# join

The relational database operator that allows you to operate on sets. Examples:

* Join on the first field and report values that are in the first set but not the second: `join -v1 nodup words > errors`

# make

References:
  * [Basics of makefiles](https://blog.mindlessness.life/2019/11/17/the-language-agnostic-all-purpose-incredible-makefile.html)

# Pipes

Connects the standard output of one program to the standard input of another:

```
tr-d’.,;:"\!\[]()’|tr’ ’’’|tr’’’\n’\
| tr ’[A-Z]’ ’[a-z]’ | sort | uniq | join -v1 - words

Note: The minus sign (-) as the second argument to join tells
it to take its first database input from its standard input rather
than from a named file. 
```

# Redirection

You can redirect standard input and output. In this example, we are connection `tr`s standard input to the `summary` file and redirecting its output to the `nopunct` file. Normally, standard input is the keyboard and standard output is the screen.

```
tr -d ’.,;:"\!\[]()’ < summary > nopunct
```

# screen

* List sessions: `screen -list`
* Reattach to a session: `screen -r #{session id}`
* Detach from session: `screen -d`
* Resume session: `screen -r`
* To detach from a running session: `ctr-a d`
* Kill a session: attach to the screen and `ctl-a :quit`

References

* [Quick Reference](http://aperiodic.net/screen/quick_reference)

# sort

* The most basic sort, where the sort key is the entire line: `sort < lowcase > sorted`

# tr

Translates one character into another. Examples

* Delete all characters provided with the `-d` flag from the `summary` file: `tr -d ’.,;:"\!\[]()’ < summary`
* Translate all tabs into spaces: `tr ’     ’ ’ ’ < nopunct > notab`
* Translate all spaces into newlines: `tr ’ ’ ’\n’ < notab > oneword`
* Translate all uppercase letters into lowercase letters: `tr ’[A-Z]’ ’[a-z]’ < oneword > lowcase`. This notation translates the nth character of `[A-Z]` into the nth character of `[a-z]`.

# uniq

Removes duplicates from _consecutive_ lines:

```
uniq < sorted > nodup
```

