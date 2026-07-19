The [main page](Home) covers the core of building a request: the verb, headers, body, and proxies. These are the rest of the HTTP knobs.

## Cookies

`-b` sets cookie data, matching curl's cookie flag so you can paste straight from a browser's "copy as curl":

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -b 'session=abc123; role=user'
```

It's a convenience wrapper. The same thing works as a header with `-H 'Cookie: ...'`.

## Client certificates

For services behind mutual TLS, hand ffuf a client certificate and key. Both are required together, one without the other won't work:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -cc client.pem -ck client.key
```

## HTTP/2

`-http2` switches to HTTP/2 against servers that support it:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -http2
```

## TLS SNI

`-sni` sets the TLS Server Name Indication explicitly, for cases where it needs to differ from the host in the URL. It does not support the FUZZ keyword:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -sni example.com
```

## Following redirects

By default ffuf reports a redirect as its status code (301, 302) and stays put. `-r` follows the redirect to its destination instead:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -r
```

Heads up: with `-r` on, a lot of responses come back 200, so lean on size, word, or regex matching rather than status codes.

## Sending the URI raw

`-raw` tells ffuf not to URL encode the request URI. Use it when your payload has to reach the server byte for byte and encoding would get in the way:

```
ffuf -w payloads.txt -u 'https://ffuf.io.fi/FUZZ' -raw
```

## Skipping the response body

`-ignore-body` makes ffuf skip downloading the response body. Status codes and headers still come through, so status and header matching work fine, but the body counters (size, words, lines) won't reflect real content. Good for speed when you only care about which paths exist:

```
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -ignore-body
```

## See also

- [Request configuration](Home#request-configuration) - verb, headers, body, and proxies
- [Preflight and postflight](Preflight-and-postflight) - run auth/setup requests around each fuzzing request
- [CLI flag reference](CLI-flags)
