Every ffuf flag, grouped the same way as `ffuf -h`, with a pointer to where each one is explained in full. Looking for a specific flag? Ctrl+F this page.

## HTTP options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-H` | Header `"Name: Value"`, repeatable | [Home: Headers](Home#headers) |
| `-X` | HTTP method to use | [Home: HTTP verb](Home#http-verb) |
| `-b` | Cookie data, curl style | [Request options: Cookies](Request-options#cookies) |
| `-cc` | Client certificate for mutual TLS | [Request options: Client certificates](Request-options#client-certificates) |
| `-ck` | Client key for mutual TLS | [Request options: Client certificates](Request-options#client-certificates) |
| `-d` | Request body (POST data) | [Home: Request body](Home#request-body-data) |
| `-http2` | Use HTTP/2 where supported | [Request options: HTTP/2](Request-options#http2) |
| `-ignore-body` | Skip downloading the response body | [Request options: Skipping the response body](Request-options#skipping-the-response-body) |
| `-r` | Follow redirects | [Request options: Following redirects](Request-options#following-redirects) |
| `-raw` | Do not URL encode the URI | [Request options: Sending the URI raw](Request-options#sending-the-uri-raw) |
| `-recursion` | Scan discovered directories recursively | [Recursion](Recursion) |
| `-recursion-depth` | Maximum recursion depth (0 = unlimited) | [Recursion: Depth](Recursion#depth) |
| `-recursion-strategy` | `default` or `greedy` recursion | [Recursion: Strategies](Recursion#strategies-default-vs-greedy) |
| `-replay-proxy` | Send matched requests through a proxy | [Home: Replay-proxy](Home#replay-proxy) |
| `-sni` | TLS SNI (no FUZZ keyword) | [Request options: TLS SNI](Request-options#tls-sni) |
| `-timeout` | Per-request timeout in seconds (default 10) | [Performance and rate: Request timeout](Performance-and-rate#request-timeout) |
| `-u` | Target URL | [Home](Home) |
| `-x` | Proxy URL (HTTP or SOCKS5) | [Home: Proxy](Home#proxy) |

## General options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-V` | Show version information | self-explanatory |
| `-ac` | Autocalibrate filters | [Autocalibration](Autocalibration) |
| `-acc` | Custom autocalibration string (implies `-ac`) | [Autocalibration: Your own strings](Autocalibration#calibrating-with-your-own-strings) |
| `-ach` | Per-host autocalibration | [Autocalibration: Per-host](Autocalibration#per-host-calibration) |
| `-ack` | Autocalibration keyword (default FUZZ) | [Autocalibration: Changing the keyword](Autocalibration#changing-the-keyword) |
| `-acs` | Autocalibration strategies (implies `-ac`) | [Autocalibration: Strategies](Autocalibration#strategies) |
| `-c` | Colorize output | [Home](Home) |
| `-config` | Load configuration from a file | [Configuration: Loading a specific config file](Configuration#loading-a-specific-config-file) |
| `-json` | Newline-delimited JSON to stdout | [Home: JSONlines output](Home#jsonlines-stdout-output) |
| `-maxtime` | Max running time for the whole run | [Performance and rate: Time limits](Performance-and-rate#time-limits) |
| `-maxtime-job` | Max running time per job | [Performance and rate: Time limits](Performance-and-rate#time-limits) |
| `-noninteractive` | Disable the interactive console | [Interactive console: Turning it off](Interactive-console#turning-it-off) |
| `-p` | Delay between requests (fixed or range) | [Performance and rate: Delay](Performance-and-rate#delay) |
| `-rate` | Requests per second cap (0 = unlimited) | [Performance and rate: Rate limiting](Performance-and-rate#rate-limiting) |
| `-s` | Silent mode | [Performance and rate: Quieting the output](Performance-and-rate#quieting-the-output) |
| `-sa` | Stop on all error conditions | [Performance and rate: Stopping on trouble](Performance-and-rate#stopping-on-trouble) |
| `-scraperfile` | Custom scraper file path | [Scraper](Scraper) |
| `-scrapers` | Active scraper groups (default all) | [Scraper](Scraper) |
| `-se` | Stop on spurious errors | [Performance and rate: Stopping on trouble](Performance-and-rate#stopping-on-trouble) |
| `-search` | Map a FFUFHASH back to its request | [FFUFHASH mapping](Ffufhash-mapping) |
| `-sf` | Stop on a wall of 403s | [Performance and rate: Stopping on trouble](Performance-and-rate#stopping-on-trouble) |
| `-t` | Concurrent threads (default 40) | [Performance and rate: Threads](Performance-and-rate#threads) |
| `-v` | Verbose output | [Home](Home) |

## Matcher options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-mc` | Match status codes | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-ml` | Match line count | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-mmode` | Matcher set operator (`and`/`or`) | [Home: Combining matchers and filters](Home#combining-matchers-and-filters) |
| `-mr` | Match regexp | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-ms` | Match response size | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-mt` | Match response time | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-mw` | Match word count | [Home: Matching and filtering](Home#matching-and-filtering) |

## Filter options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-fc` | Filter status codes | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-fl` | Filter line count | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-fmode` | Filter set operator (`and`/`or`) | [Home: Combining matchers and filters](Home#combining-matchers-and-filters) |
| `-fr` | Filter regexp | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-fs` | Filter response size | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-ft` | Filter response time | [Home: Matching and filtering](Home#matching-and-filtering) |
| `-fw` | Filter word count | [Home: Matching and filtering](Home#matching-and-filtering) |

## Input options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-D` | DirSearch wordlist compatibility mode | [Input methods: DirSearch mode](Input-methods#dirsearch-compatibility-mode) |
| `-e` | Comma separated extensions | [Input methods: Extensions](Input-methods#extensions) |
| `-enc` | Encoders for keywords | [Encoders](Encoders) |
| `-ic` | Ignore wordlist comments | [Input methods: Ignoring comments](Input-methods#ignoring-comments) |
| `-input-cmd` | Generate input from a command | [Input methods: Input from a command](Input-methods#input-from-a-command) |
| `-input-num` | Number of inputs for `-input-cmd` | [Input methods: Input from a command](Input-methods#input-from-a-command) |
| `-input-shell` | Shell used for `-input-cmd` | [Input methods: Input from a command](Input-methods#input-from-a-command) |
| `-mode` | Multi-wordlist mode (clusterbomb/pitchfork/sniper) | [Home: Multiple wordlists](Home#multiple-wordlists) |
| `-request` | Raw HTTP request file | [Home: Request configuration](Home#request-configuration) |
| `-request-proto` | Protocol for the raw request | [Home: Request configuration](Home#request-configuration) |
| `-w` | Wordlist path and optional keyword | [Home: Wordlists](Home#wordlists) |

## Output options

| Flag | What it does | Documented in |
| --- | --- | --- |
| `-audit-log` | Log every request, response, and config | [Home: Saving more than the summary](Home#saving-more-than-the-summary) |
| `-debug-log` | Write internal logging to a file | [Home: Saving more than the summary](Home#saving-more-than-the-summary) |
| `-o` | Write output to a file | [Home: Output](Home#output) |
| `-od` | Store matched responses in a directory | [Home: Saving more than the summary](Home#saving-more-than-the-summary) |
| `-of` | Output file format | [Home: Output](Home#output) |
| `-or` | Skip the output file when there are no results | [Home: Saving more than the summary](Home#saving-more-than-the-summary) |
