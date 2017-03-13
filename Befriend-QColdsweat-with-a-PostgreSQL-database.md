## Don't bother compiling PostgreSQL from source (unless you cross-compile)

Why? Because I tried :). When I compiled PostgreSQL v9.5.5 with Entware's `gcc`, the compiled binaries were linked against Entware's shared (dynamic) libraries, including GLIBC. It means that every required library is looked up and loaded again when the compiled binary is executed. Not surprising that Entware's `gcc` compiles against Entware's libraries. Problem is, system libraries were looked up and loaded when I tried to execute the compiled binary. It would seem that QNAP's linker is distinct from Entware's and logically, it prefers system libraries (not Entware's). But system libraries are VERY old (at least, QTS's GLIBC is leaps and bounds behind Entware's) and the compiled binary simply did not run.

In case you're like me and get the brilliant idea to make QNAP's linker prefer Entware's libraries, **DON'T**. You see, QTS's system tools are compiled against system libraries, and **DYNAMICALLY**. If you point the linker to Entware's libraries instead, pretty much all system tools (including `echo`) will crap out on segmentation faults. In general, no software can cope with newer versions of libraries without extra modifications.

The solution might be to run Postgre in some sort of virtual environment. However, that is not among my Linux skills yet and even then, it's a bit of a hassle. Another solution is static compilation (embeds the referenced libraries into the binaries) but Entware's `gcc` doesn't support that. In short, we've hit a deadlock of sorts, with the most obvious way out being cross-compilation.

To complete the explanation, [this](https://github.com/SkyCrawl/QColdsweat/blob/master/shared/install-postgre-9.5.5.sh) was my installation process.

## What are my options then?

__WORK UNDER PROGRESS:__  
I haven't actually tried to use Coldsweat with a PostgreSQL database yet. Feel free to try :).

Coldsweat uses the [psycopg2](https://github.com/psycopg/psycopg2) python module to communicate with PostgreSQL and at the time of writing, its [compatibility](https://github.com/psycopg/psycopg2/blob/master/doc/src/install.rst) is:
* Python 2 versions from 2.6 to 2.7
* Python 3 versions from 3.1 to 3.6
* PostgreSQL server versions from 7.4 to 9.6
* PostgreSQL client library version from 9.1

Major versions of `psycopg2` seem to be released annualy (the latest in July 2016) so it's going to take some time until PostgreSQL v9.6.x is fully supported. I can not be sure but it seems that the latest source is compatible with PostgreSQL v9.6.x, despite no official release marks that yet.

The most convenient way to install PostgreSQL on QNAP is via App Center. Tread carefully, however, as the App Center QPKGs are not updated very often and you might be left with an early database version for a LONG time :). Alternatively, [QPostgreSQL](https://forum.qnap.com/viewtopic.php?f=320&t=112074&p=576866&hilit=postgresql#p576866) seems to offer the latest PostgreSQL version for non-ARM machines.
