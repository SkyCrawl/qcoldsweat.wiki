Well... if I compile PostgreSQL v9.5.5 with Entware's `gcc`, the compiled binaries are linked against Entware's shared (dynamic) libraries, including GLIBC. It means that every required library is looked up and loaded again when the compiled binary is executed. The problem is:
* Linker prefers system libraries (not Entware's) by default but system libraries are quite old... QTS's GLIBC is leaps and bounds behind of the Entware's and the compiled binaries won't run.
* Should we try to make the linker prefer Entware's libraries, the system's binaries will in turn start to crap out on segmentation faults. I don't know of a way of changing the order for a single command and even if there is one, I don't think it's a solution that we can apply for every call of the database's binaries, including from within Coldsweat (perhaps).
* Finally, we can't compile the database statically (embeds the referenced libraries into the binaries) because that is not supported by Entware's `gcc`.

So, in short:

1. QNAP is being slacky with the libraries ("who cares... as long as it works, right?") which have NOT been compiled statically, leaving us no options at controlling the linker at runtime...
2. Entware's GCC doesn't support static compilation (`LDFLAGS="-static"`) and the packages contain no static libraries.
3. As far as I know, GCC doesn't allow to specify the target GLIBC and even if it does, we would still have to pass through the database's Makefiles somehow.

A pretty nice deadlock, with only one way out: cross-compilation.

What freaks me out is that I've been able to compile and use:
* GNU grep and GNU readline.
* Some Python modules with C extensions.

using the exact same compilation process - no issues whatsoever. I'm way too disgusted to continue this anytime soon, sorry. Humanity's creations seem not to make any sense perhaps a little too often.

__Outdated:__  
I recommend trying with [QPostgreSQL](https://forum.qnap.com/viewtopic.php?f=320&t=112074&p=576866&hilit=postgresql#p576866), unless your QNAP's architecture is ARM in which case it's probably a better idea to go with the outdated PostgreSQL QPKG available through App Center.

Coldsweat uses the [psycopg2](http://initd.org/psycopg/docs/install.html) python module to communicate with PostgreSQL and at the time of writing, the following versions are supported:
* Python 2 versions from 2.5 to 2.7
* PostgreSQL versions from 7.4 to 9.5

Major versions of 'psycopg2' seem to be released annualy (the latest in July 2016) so it's going to take some time until PostgreSQL v9.6.x is supported.