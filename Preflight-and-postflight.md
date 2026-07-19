Some targets won't answer a fuzzing request until you've done something first: logged in, fetched a CSRF token, opened a session. Preflight requests handle that. ffuf runs one or more raw HTTP requests **before** each fuzzing request, pulls values out of their responses with a regex, and injects those values into the fuzzing request. Postflight requests are the mirror image: raw requests run **after** each fuzzing request, for cleanup or logging.

## The idea in one example

Say the app hands out a CSRF token on `/login` that every subsequent request must echo back. Put the login request in a file:

```
GET /login HTTP/1.1
Host: target.example
```

Then extract the token from its response and inject it into the fuzzing request:

```
ffuf -w wordlist.txt -u 'https://target.example/FUZZ' \
  -preflight login.txt \
  -preflight-var 'CSRFTOKEN:csrf_token=([a-f0-9]+)' \
  -H 'X-CSRF-Token: CSRFTOKEN'
```

Before each fuzzing request ffuf sends `login.txt`, runs the regex `csrf_token=([a-f0-9]+)` against the response, and substitutes the first capture group everywhere the keyword `CSRFTOKEN` appears in the fuzzing request (here, the `X-CSRF-Token` header). Pick a distinctive keyword name, exactly like `FUZZ`: it's a plain search-and-replace, so a short or common name will over-match.

## The flags

| Flag | Meaning |
| --- | --- |
| `-preflight <file>` | A raw HTTP request file to run before each fuzzing request. Repeatable; order matters. |
| `-preflight-var "NAME:regex"` | Extract a variable from the **preceding** `-preflight` response. Repeatable. |
| `-postflight <file>` | A raw HTTP request file to run after each fuzzing request. Repeatable. |
| `-postflight-var "NAME:regex"` | Extract a variable from the preceding `-postflight` response. |
| `-preflight-mode` | `per-request` (default) or `per-thread`. See [Modes](#per-request-vs-per-thread). |
| `-preflight-error` | `abort` (default) or `ignore`. See [When things fail](#when-things-fail). |

A `-preflight-var` binds to the `-preflight` right before it on the command line, so you can extract from each request in a chain:

```
ffuf ... -preflight login.txt   -preflight-var 'SID:sid=(\w+)' \
         -preflight token.txt   -preflight-var 'CSRF:token=(\w+)'
```

Variables accumulate down the chain: a value extracted from `login.txt` is available for substitution into `token.txt` and into the fuzzing request.

## The variable syntax

`-preflight-var` takes `NAME:regex`, split on the **first** colon, so the regex itself can contain colons. The name is the keyword you substitute (like `FUZZ`), and the regex's **first capture group** is the value:

```
-preflight-var 'CSRFTOKEN:name="csrf" value="([^"]+)"'
```

Both halves must be non-empty, and the regex must have a capture group. An invalid regex is reported when ffuf starts, not mid-scan.

## The request file format

A preflight/postflight file is a Burp-style raw HTTP request: a request line, headers, a blank line, then an optional body.

```
POST /login HTTP/1.1
Host: target.example
Content-Type: application/x-www-form-urlencoded

username=admin&password=hunter2
```

- A **relative path** in the request line (`/login`) takes its scheme and host from your `-u` target. An absolute URL (`https://other.example/login`) is used as-is, and a `Host:` header is honoured.
- The request **inherits the `-H` headers** you set on the main scan, so shared auth carries over without repeating it.
- `Content-Length` is computed for you.
- These files are static: fuzzing keywords like `FUZZ` are **not** substituted into them (preflight runs before the payload is applied). They're for setup, not for fuzzing a second location.

## Per-request vs per-thread

`-preflight-mode` controls how often the preflight chain runs:

- **`per-request`** (default) runs the whole chain before **every** fuzzing request, so each request gets freshly extracted values. Correct always, but it doubles (or more) your request count against the target.
- **`per-thread`** runs the chain **once per concurrency lane** and reuses the extracted values across every request on that lane. This amortizes an expensive setup, log in once, reuse the token for thousands of payloads, instead of logging in per payload.

Use `per-thread` when the token or session stays valid for the length of the run. Its one caveat: the value is captured once and never refreshed, so if the token expires mid-scan the requests on that lane start failing. When that happens, `restart` from the [interactive console](Interactive-console) or drop back to `per-request`.

## When things fail

`-preflight-error` decides what happens when a preflight request fails or its regex doesn't match:

- **`abort`** (default) fails the request. With a preflight that must succeed (you can't fuzz without the token), this is what you want.
- **`ignore`** carries on. The variable simply isn't set, so its keyword is sent to the target as the literal string (e.g. a literal `CSRFTOKEN`). Useful when the extra request is best-effort.

Postflight failures never discard your result: the fuzzing response is always recorded, a postflight error is only logged.

## Config file

Preflights can live in a [config file](Configuration) instead of the command line, so a reusable job doesn't need a long invocation:

```toml
[[http.preflights]]
request_file = "login.txt"

[[http.preflights.vars]]
name = "CSRFTOKEN"
regex = "csrf_token=([a-f0-9]+)"
```

Anything on the command line is appended to what the config file defines.

## Safety notes

ffuf is often pointed at targets you don't fully trust, and preflight injects values that come **from the target's own response** back into your requests. A few guardrails follow from that:

- **Preflight and postflight requests count toward `-rate` and `-p`.** They go through the same rate limiter as fuzzing requests, so your configured rate bounds the total volume, not just the fuzzing traffic. Remember that `per-request` mode multiplies your request count.
- **A captured value can't change the target host.** If an extracted value would move the request to a different host than your `-u` target (which could ship your auth headers somewhere you didn't intend), ffuf refuses to send it. Keep extracted variables out of the URL's host; use them in the path, query, headers, or body.
- **Control characters in a captured value are rejected**, so a malformed or hostile response can't smuggle CR/LF into your outgoing request.

## See also

- [Request options](Request-options) - the other HTTP request knobs
- [Performance and rate](Performance-and-rate) - the rate limit these requests also honour
- [Interactive console](Interactive-console) - `restart` a job whose per-thread token expired
- [CLI flag reference](CLI-flags)
