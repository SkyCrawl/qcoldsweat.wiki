Work under progress :). Looks like I'll have to make a guide (and more, look forward to it) for this too.

__Outdated:__  
I haven't ventured to this area so feel free to discover new lands for yourself. I recommend trying with [QPostgreSQL](https://forum.qnap.com/viewtopic.php?f=320&t=112074&p=576866&hilit=postgresql#p576866), unless your QNAP's architecture is ARM in which case it's probably a better idea to go with the outdated PostgreSQL QPKG available through App Center.

Coldsweat uses the [psycopg2](http://initd.org/psycopg/docs/install.html) python module to communicate with PostgreSQL and at the time of writing, the following versions are supported:
* Python 2 versions from 2.5 to 2.7
* PostgreSQL versions from 7.4 to 9.5

Major versions of 'psycopg2' seem to be released annualy (the latest in July 2016) so it's going to take some time until PostgreSQL v9.6.x is supported.