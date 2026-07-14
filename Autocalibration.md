Some targets answer with a 200 OK (or a 301, or a soft 404) to basically every path you throw at them. Run a wordlist against one of those and your results are buried under thousands of identical false positives. Autocalibration is ffuf figuring out that noise on its own and filtering it out for you, so you don't have to eyeball the "not found" size and add a `-fs` by hand.

Turn it on with `-ac`:

```
# Let ffuf calibrate its own filters before the real run
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -ac
```

## What it actually does

Before the real fuzzing starts, ffuf sends a handful of requests for paths that almost certainly do not exist: random strings, a made-up `admin` directory, a bogus `.htaccess`, and similar. These are the calibration probes.

If those junk requests come back as something that *would* be matched (so, noise you'd otherwise have to wade through), ffuf compares the probe responses to each other and looks for something they all share. It checks in this order:

1. Response size
2. Word count
3. Line count

The first attribute that is identical across the probes becomes an automatic filter. So if every bogus path returns a page of exactly 4242 bytes, ffuf adds the equivalent of `-fs 4242` for you and you never see those hits. If the sizes differ but the word counts match, it filters on words instead, and so on.

One thing worth knowing: calibration only kicks in for responses that your matchers would have accepted anyway. If a probe is already filtered out or doesn't match, ffuf ignores it, so calibration never invents a filter for traffic you were never going to see.

## Strategies

The probes come from a strategy. ffuf ships two, and writes them to your config directory (`$XDG_CONFIG_HOME/ffuf/autocalibration/`) as `basic.json` and `advanced.json` the first time you run it.

- **basic** (the default): random strings, a fake `admin` path, and a fake `.htaccess`.
- **advanced**: everything in basic, plus fake *directory* paths (a random `admin.../` and a random `.../`). Reach for this when you're fuzzing directories and the server treats a trailing slash differently.

Pick a strategy with `-acs`. It implies `-ac`, so you don't need both:

```
# Use the advanced strategy
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -acs advanced
```

Because the strategies are just JSON files in your config directory, you can add your own. Drop a `mystrategy.json` next to the built-in ones with the same shape (a name mapped to a list of probe inputs) and call it with `-acs mystrategy`. `-acs` can be given more than once to stack strategies.

## Calibrating with your own strings

If you already know what the junk looks like, skip the strategies and hand ffuf the exact calibration inputs with `-acc`. This also implies `-ac`:

```
# Calibrate against inputs you choose
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -acc nonexistent1 -acc nonexistent2
```

## Per-host calibration

If a single run hits more than one host (for example you're fuzzing the `Host` header, or you're recursing across subdomains), one global filter is the wrong tool, because each host has its own idea of a "not found" page. `-ach` calibrates separately for every host it sees:

```
# Calibrate each host on its own
ffuf -w wordlist.txt -u 'https://FUZZ.ffuf.io.fi/' -H 'Host: FUZZ' -ach
```

## Changing the keyword

By default calibration substitutes its probes into the `FUZZ` keyword. If your fuzzing keyword is something else, point calibration at it with `-ack`:

```
ffuf -w wordlist.txt:PATH -u 'https://ffuf.io.fi/PATH' -ac -ack PATH
```

## What to expect

When calibration finds something, ffuf adds the filter itself and the run continues with that filter active, so the count of matches you see drops to the interesting ones. If the probes have nothing in common (no shared size, word, or line count), ffuf tells you it couldn't calibrate and runs without adding a filter, in which case you're back to filtering by hand.

## See also

- [Matching and filtering](Home#matching-and-filtering) - the filters autocalibration sets for you
- [Recursion](Recursion) - where per-host calibration earns its keep
- [CLI flag reference](CLI-flags)
