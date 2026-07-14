Wordlists (covered on the [main page](Home)) are the usual way to feed ffuf, but they aren't the only one. This page covers the rest: generating inputs from a command, and reshaping wordlist entries on the fly.

## Input from a command

Instead of a file, you can have ffuf run a command and use its output as the payload. That's `-input-cmd`, and it's how you fuzz with generated or stateful input: sequential IDs, values from another tool, anything you can script.

A command has no natural length, so you have to tell ffuf how many iterations to run with `-input-num`:

```
# 200 requests, payload comes from the command each time
ffuf -input-cmd 'seq 1 200' -input-num 200 -u 'https://ffuf.io.fi/user/FUZZ'
```

Before each iteration ffuf sets an environment variable `FFUF_NUM` to the current index, so your command can produce different output per request:

```
# Vary the payload with FFUF_NUM
ffuf -input-cmd 'echo id-$FFUF_NUM' -input-num 100 -u 'https://ffuf.io.fi/FUZZ'
```

`-input-cmd` overrides `-w`. Assign it to a keyword the same way as a wordlist, by appending a colon and the keyword name:

```
ffuf -input-cmd 'seq 1 100':NUM -u 'https://ffuf.io.fi/item/NUM'
```

The command runs through `/bin/sh -c` on Unix and `cmd /C` on Windows by default. Point it at a different shell with `-input-shell`:

```
ffuf -input-cmd 'my-generator' -input-shell /bin/zsh -input-num 100 -u 'https://ffuf.io.fi/FUZZ'
```

One thing to watch: if the command fails on a given iteration, ffuf uses an empty payload for that request rather than stopping the run. Test your command on its own first so you're not fuzzing with blanks.

## Extensions

`-e` takes a comma separated list of extensions and expands your wordlist with them. Each word is tried both on its own *and* with each extension appended, so a single `admin` entry becomes `admin`, `admin.php`, and `admin.bak`:

```
# Each word, plus .php and .bak variants
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -e .php,.bak
```

Note this expansion applies to the `FUZZ` keyword. If you're using custom keywords, put the extension variants in the wordlist itself.

## DirSearch compatibility mode

DirSearch style wordlists carry a `%EXT%` placeholder where an extension should go. `-D` switches ffuf into that mode: used together with `-e`, it replaces `%EXT%` (case insensitive) with each of your extensions, producing one entry per extension instead of treating the token literally.

```
# %EXT% in the list becomes .php and .html
ffuf -w dirsearch_list.txt -u 'https://ffuf.io.fi/FUZZ' -D -e .php,.html
```

A line like `index%EXT%` turns into `index.php` and `index.html`. Lines without the placeholder are used as-is.

## Ignoring comments

Some wordlists carry `#` comments or metadata. `-ic` skips them: a line starting with `#` is dropped entirely, and a trailing ` #comment` after a word is trimmed off so only the word is fuzzed.

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -ic
```

## See also

- [Encoders](Encoders) - transform payloads on the way out
- [Wordlists](Home#wordlists) - the default input method
- [CLI flag reference](CLI-flags)
