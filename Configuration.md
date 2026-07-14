Previously ffuf read the (optional) static configuration file from `$HOME/.ffufrc`, but as pointed out by many the best practice would be using application directory `$XDG_CONFIG_HOME` which typically points to `$HOME/.config`. While ffuf keeps still falling back on the original config file location, it will initially try to read `$XDG_CONFIG_HOME/ffuf/ffufrc` (note that the actual file is not a dotfile anymore).

Various additional directories are also created under `$XDG_CONFIG_HOME/ffuf` for some of other ffuf features.

## Loading a specific config file

The `ffufrc` above is read automatically. To load a different config file for a single run, point ffuf at it with `-config`:

```
ffuf -config ./engagement.ffufrc -w wordlist.txt -u 'https://ffuf.io.fi/FUZZ'
```

The file is TOML. Its settings are applied first, and anything you pass on the command line overrides them, so you can keep your common options (threads, headers, default matchers) in a config file and change just the per-run pieces on the command line.


## XDG?

This is a standard [specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) to help users to control where their application data is stored. Defaults for the `$XDG_CONFIG_HOME` that ffuf uses are as follows for different operating systems: 

| *nix         | macOS              | Windows            |
| ------------ | ------------------ | ------------------ |
| `~/.config`  | `~/Library/Application Support` | `%LOCALAPPDATA%` | 

## Additional subdirectories

### History

Ffuf will save the ffuf command history under `$XDG_CONFIG_HOME/ffuf/history/` to support [ffufhash mapping](https://github.com/ffuf/ffuf/wiki/Ffufhash-mapping) functionality. There will be individual directories created under this directory for each tool invocation.

### Scraper

A directory `$XDG_CONFIG_HOME/ffuf/scraper/` is created to store [scraper](https://github.com/ffuf/ffuf/wiki/Scraper) rules and definitions.

## See also

- [FFUFHASH mapping](Ffufhash-mapping) - uses the history directory
- [Scraper](Scraper) - uses the scraper directory
- [CLI flag reference](CLI-flags)