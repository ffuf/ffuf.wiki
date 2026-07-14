Sometimes the raw wordlist entry isn't what you want on the wire. You want it URL encoded, base64 wrapped, hashed, or run through a couple of those in sequence. `-enc` does that transformation for you at request time, so your wordlist stays clean and readable.

The format is `KEYWORD:encoder`, and you can chain encoders by separating them with spaces:

```
# URL encode the FUZZ payload
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -enc 'FUZZ:urlencode'
```

```
# Base64 encode, then URL encode the result
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ' -enc 'FUZZ:b64encode urlencode'
```

Chained encoders run left to right, so `b64encode urlencode` base64s the word first and then URL encodes that base64 string.

Encode different keywords differently by separating the groups with a comma:

```
ffuf -w users.txt:USER -w tokens.txt:TOKEN -u 'https://ffuf.io.fi/?u=USER&t=TOKEN' \
     -enc 'USER:urlencode,TOKEN:b64encode'
```

If you name an encoder that doesn't exist, ffuf stops and tells you, so a typo fails loudly rather than sending the raw value.

## Available encoders

Encoding is provided by [pencode](https://github.com/ffuf/pencode). The full set:

**Encoders**
`b64encode`, `hexencode`, `jsonescape`, `xmlescape`, `urlencode`, `urlencodeall`, `unicodeencodeall`, `utf16`, `utf16be`, `lower`, `upper`

**Decoders**
`b64decode`, `hexdecode`, `jsonunescape`, `xmlunescape`, `urldecode`, `unicodedecode`

**Hashes**
`md5`, `sha1`, `sha224`, `sha256`, `sha384`, `sha512`

A couple worth calling out:

- `urlencode` encodes the characters that normally need it; `urlencodeall` encodes *every* character, which is useful against filters that only look for specific literal bytes.
- The hash encoders turn the payload into its hex digest, handy when an API expects a hashed token rather than the raw value.

```
# Send the sha256 of each word
ffuf -w wordlist.txt -u 'https://ffuf.io.fi/verify/FUZZ' -enc 'FUZZ:sha256'
```

## See also

- [Input methods](Input-methods) - other ways to shape and source input
- [CLI flag reference](CLI-flags)
