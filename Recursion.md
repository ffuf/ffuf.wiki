Recursion lets ffuf find a directory and then automatically start fuzzing inside it, walking down the tree in a single run. Instead of finding `/admin`, stopping, and re-running ffuf against `/admin/FUZZ` yourself, ffuf queues that job and gets to it.

Two rules before it works:

- Only the `FUZZ` keyword is supported.
- Your URL (`-u`) has to end in `FUZZ`. ffuf refuses to start otherwise, so this isn't something you can get subtly wrong.

```
# Recurse into directories as they're found
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -recursion
```

When ffuf decides to recurse, it prints the queued job and keeps fuzzing the current one until it's done:

```
[INFO] Adding a new job to the queue: https://ffuf.io.fi/admin/FUZZ
```

The new job reuses the same wordlist and settings, with `/FUZZ` tacked onto the directory it found.

## Strategies: default vs greedy

`-recursion-strategy` controls what counts as worth recursing into.

- **default** (the default): recurse only into real directories. ffuf treats a match as a directory when the server redirects it to the same path with a trailing slash, the classic `301` from `/admin` to `/admin/`. Conservative, and it keeps the queue tight.
- **greedy**: recurse into every match by appending `/FUZZ` to it, directory or not. This digs deeper and catches directories that don't announce themselves with a redirect, at the cost of a lot more requests.

```
# Recurse on every match, not just redirects
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -recursion -recursion-strategy greedy
```

## Depth

By default recursion has no depth limit: ffuf follows the tree as far down as it keeps finding things. Cap it with `-recursion-depth`:

```
# Never go deeper than two levels
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -recursion -recursion-depth 2
```

When a match sits past the limit, ffuf leaves it alone and says so instead of silently dropping it:

```
[WARN] Directory found, but recursion depth exceeded. Ignoring: https://ffuf.io.fi/admin/deeper/
```

## Working with the queue

Every directory ffuf recurses into becomes a queued job, and you don't have to just watch them pile up. The [Interactive console](Interactive-console) lets you inspect and prune the queue while the scan runs: `queueshow` lists the jobs, `queuedel` drops one you don't care about, and `queueskip` jumps to the next. That pairs well with greedy runs, where the queue can grow fast.

## See also

- [Interactive console](Interactive-console) - inspect and prune the recursion queue live
- [Performance and rate](Performance-and-rate) - cap runtime so one branch doesn't run away
- [CLI flag reference](CLI-flags)
