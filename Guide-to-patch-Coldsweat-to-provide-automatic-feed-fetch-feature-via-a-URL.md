Prerequisites:

1. Install ColdsweatQPKG.
2. Gain sFTP access to your QNAP.
3. Make yourself familiar with [ColdsweatQPKG's folder structure](https://github.com/SkyCrawl/coldsweat-qpkg/wiki#coldsweatqpkgs-folder-structure).

## Step 1

Add the following to `<application-folder>/coldsweat/coldsweat/frontend.py`:
```
@GET(r'^/feeds/fetch$')
def feed_fetch_all_now(self):
	if config.web.fetch_override:
		fc = FeedController()
		fc.fetch_all_feeds()
		return self.entry_list()
	else:
		raise HTTPForbidden('This feature has not been allowed')
```

## Step 2

There are two array definitions in `<application-folder>/coldsweat/coldsweat/config.py`:
```
DEFAULTS = {
    'min_interval'      : '900',
    'max_errors'        : '50',
    'max_history'       : '7',
    'timeout'           : '10',
    'processes'         : '4',
    'level'             : 'INFO',
    'filename'          : '',       # Don't log
    'static_url'        : '',
    'load'              : ''
}

converters = {
    'min_interval'  : parser.getint,
    'max_errors'    : parser.getint,
    'max_history'   : parser.getint,
    'timeout'       : parser.getint,
    'processes'     : parser.getint,
}
```

Add this to the DEFAULTS array:
```
'fetch_override'	: 'no',
```

Add this into CONVERTERS array:
```
'fetch_override': parser.getboolean,
```

## Step 3

Add the following to `<data-folder>/config`:
```
; If enabled, all feeds will be re-fetched when 'http://<host>:<port>/feeds/fetch' is called, regardless of 'min_interval'.
fetch_override: yes
```

## Step 4

Restart the QPKG :). Equivalent to disable/enable operations in your App Center.
