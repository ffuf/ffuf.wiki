Ffuf has a powerful built-in scraper that does some heavy lifting on your behalf. Common use cases are fingerprinting 
interesting software, passively looking for exposed credentials (of a known format) or just simply saving HTML titles
for pages matched.

## How it works?

You can create and store multiple scraper rules in a specific [configuration directory](Configuration) in JSON format.
Upon initialization ffuf will read all `.json` files from the directory, and applies the rules for the run. 

If a rule group should be loaded or not is defined by a boolean variable `active` in the scraper group definition and by 
the value of a command line variable `scrapers` which defaults to `all`. 

If the rule group active value is `false` that specific group will be loaded only when explicitly specified by the 
command line variable `scrapers`.

## Rule groups
Each JSON file in the scraper rule directory is considered as a rule group that can be activated or deactivated by using
the rulegroup name in `scrapers` command line variable value. The command line variable is comma delimited so you can 
activate multiple otherwise deactivated groups while still applying the active-by-default rules. 

For example: `-scrapers "all, website_info"`

## Match targets

You can control if a rule should be matched against only for responses that are matched but not filtered out by generic
ffuf filtering or just plain out for everything. In the situation where a rule matches for otherwise filtered out
response, that responses is therefore considered a match and will be printed out. This behavior is controlled by a
boolean rule variable `onlymatched`. This option exists as while you may want to see webpage titles only for matched
responses, you probably still want to know if some filtered out response would contain sensitive credentials.

Additionally you can specify if ffuf should try to scrape data from either HTTP response headers, body or both. This is defined using
the variable `target` in a rule definition. Accepted values for this variable are `headers`, `body` and `all`. 

## Rule formats

The ffuf scraper functionality supports two different formats: regular expressions and jquery-like selector syntax.
The flavor is defined with a rule variable `type`, which currently has two applicable values: `regexp` and `query`.

### Regular expressions

For regular expressions the Go flavor of regular expressions further explained in
[https://github.com/google/re2/wiki/Syntax](https://github.com/google/re2/wiki/Syntax) is used.

#### Example: urls.json
```json
{
        "active": false,
        "groupname": "http_urls",
        "rules": [
                {
                    "name": "url",
                    "rule": "https?:\\\/\\\/(?:www\\.)?[-a-zA-Z0-9@:%._\\+~#=]{1,256}\\.[a-zA-Z0-9()]{1,6}\\b(?:[-a-zA-Z0-9()@:%_\\+.~#?&\/\/=]*)",
                    "target": "all",
                    "type": "regexp",
                    "onlymatched": true,
                    "action": [
                        "output"
                    ]
                }
        ]
}
```

As you can see, for this rule the value of variable `active` is `false`, meaning that this rule group will only be
activated if the command line variable `-scrapers` has the group name `http_urls` in it.

The rule variable `type` tells ffuf that this is a regular expression.

### Jquery-like selectors

As regular expressions are viewed borderline human hostile by many, and the as its syntax works horribly for HTML,
another option for HTML parsing is provided. As an example, with the selectors you can match the webpage title with an 
expression: `html>head>title`

#### Example: website_info.json
```json
{
        "active": true,
        "groupname": "website_info",
        "rules": [
                {
                    "name": "html_title",
                    "rule": "html>head>title",
                    "target": "body",
                    "type": "query",
                    "onlymatched": true,
                    "action": [
                        "output"
                    ]
                }
        ]
}
```

The rule only matches the response body using the jquery-like matcher, and will only scrape data off from responses not
filtered out by ffuf as the `onlymatched` is `true`

## Pitfalls

As JSON format is used for storing the scraper ruleset, the user must be careful to JSON escape the regular expressions
in order for them to work correctly.

## What about the action?

Currently the only respected value for the `action` variable is `output` that prints out the scraper results. This is
reserved for future development for things like feeding CSRF tokens from previous requests in to the following ones.

## What not to expect

Scraper data in CSV output, because a variable amount of values in a format like CSV just doesn't work for post processing.

## See also

- [Matching and filtering](Home#matching-and-filtering) - what the onlymatched rule keys off
- [CLI flag reference](CLI-flags)