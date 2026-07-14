ffuf goes fast by default, sometimes faster than you or the target want. These flags control how hard it pushes and when it gives up.

## Threads

`-t` sets how many requests run at once. The default is 40, quick without being reckless. Turn it down to be gentle on a fragile target, or up for something that can take it:

```
# 100 concurrent requests
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -t 100
```

## Rate limiting

Threads cap concurrency, but not requests per second. `-rate` puts a ceiling on the total request rate across all threads. Default is 0, which means no limit. Reach for it when a target rate-limits, or when you want to stay quiet:

```
# No more than 50 requests per second
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -rate 50
```

You can also change the rate live from the [Interactive console](Interactive-console) with the `rate` command.

## Delay

`-p` adds a pause between requests. Give it a single number for a fixed delay, or a range for a random one, which helps you look less like a script:

```
# Fixed 0.5s between requests
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -p 0.5

# Random delay between 0.1 and 2.0 seconds
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -p 0.1-2.0
```

## Request timeout

`-timeout` is how long ffuf waits for a single response before giving up on it, in seconds. Default is 10. Raise it for slow targets, lower it to move past dead hosts faster:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -timeout 5
```

## Time limits

Two flags cap how long things run, both in seconds, both defaulting to 0 (no limit):

- `-maxtime` caps the whole run. When the total time is up, ffuf stops, queued jobs and all.
- `-maxtime-job` caps each job. When a single job runs long, ffuf abandons it and moves to the next queued one instead of killing the run. This is the one you want with [recursion](Recursion) or sniper, where one job shouldn't eat the whole budget.

```
# Five minutes for the whole run, no single job longer than 60 seconds
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -recursion -maxtime 300 -maxtime-job 60
```

## Stopping on trouble

ffuf can bail on its own when a target clearly isn't cooperating. It waits until it has a decent sample (more than 50 requests) before making the call.

- `-sf` stops when more than 95% of responses are `403 Forbidden`, the classic sign you've been blocked.
- `-se` stops on a flood of spurious errors (more errors than twice your thread count).
- `-sa` turns on both of the above, and also stops when more than 20% of responses are `429 Too Many Requests`.

```
# Stop if we're obviously blocked or erroring out
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -sa
```

## Quieting the output

`-s` runs silent: no progress line, no banner, just the matched results. Handy when you're piping ffuf into another tool.

```
ffuf -s -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ'
```

## See also

- [Recursion](Recursion) - queued jobs that maxtime-job applies to
- [Interactive console](Interactive-console) - change the rate mid-run
- [CLI flag reference](CLI-flags)
