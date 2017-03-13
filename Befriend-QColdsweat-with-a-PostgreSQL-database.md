Coldsweat uses the [psycopg2](https://github.com/psycopg/psycopg2) python module to communicate with PostgreSQL and at the time of writing, its [compatibility](https://github.com/psycopg/psycopg2/blob/master/doc/src/install.rst) is:
* Python 2 versions from 2.6 to 2.7
* Python 3 versions from 3.2 to 3.6
* PostgreSQL server versions from 7.4 to 9.6
* PostgreSQL client library version from 9.1

This means that psycopg2 v2.7.1 supports PostgreSQL v9.6.x and therefore, QColdsweat supports PostgreSQL v9.6.x. At the time of writing, you could use one of the following QPKGs:
* App Center (depending on QTS and your NAS model): PostgreSQL v9.6.0.1.
* App Center (depending on QTS and your NAS model): PostgreSQL v9.3.4.2.
* [QNAP forum](https://forum.qnap.com/viewtopic.php?f=320&t=112074&hilit=postgresql) (non-ARM machines): PostgreSQL v9.5.4.

All of those should be supported :).

## Step 1: Install QColdsweat

See the [README](https://github.com/SkyCrawl/QColdsweat).

## Step 2: Install PostgreSQL

As denoted above.

## Step 3: Install 'psycopg2' (requires command line)

1. SSH into your QNAP.
2. Execute `/sbin/getcfg "QColdsweat" "Install_Path" -f "/etc/config/qpkg.conf"`.
    * This will output the folder where QColdsweat has been installed.
3. Navigate to the parent folder of the folder returned in step 2.
4. From there, navigate to the sub-folder where PostgreSQL has been installed.
    * Should be something like `./PostgreSQL96`.
5. Execute:

```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$(pwd)/lib"
export PATH="$PATH:$(pwd)/bin"
pip install psycopg2
```

## Step 4: Setup the database

__WORK UNDER PROGRESS:__  
I haven't succeeded in getting through yet, feel free to try yourself :). Guide:
<https://www.postgresql.org/docs/9.1/static/server-start.html>

Eventually, we'll have to change Coldsweat's config, like [this](https://github.com/SkyCrawl/QColdsweat/wiki/Befriend-QColdsweat-with-a-MySQL-like-database#step-4-ssh-or-sftp-into-your-qnap).

## Final note: don't bother installing from source

Why? Because I tried :). When I compiled PostgreSQL v9.5.5 with Entware's `gcc`, the compiled binaries were linked against Entware's shared (dynamic) libraries, including GLIBC. It means that every required library is looked up and loaded again when the compiled binary is executed. Not surprising that Entware's `gcc` compiles against Entware's libraries. Problem is, system libraries were looked up and loaded when I tried to execute the compiled binary. It would seem that QNAP's linker is distinct from Entware's and logically, it prefers system libraries (not Entware's). But system libraries are VERY old (at least, QTS's GLIBC is leaps and bounds behind Entware's) and the compiled binary simply did not run.

In case you're like me and get the brilliant idea to make QNAP's linker prefer Entware's libraries, **DON'T**. You see, QTS's system tools are compiled against system libraries, and **DYNAMICALLY**. If you point the linker to Entware's libraries instead, pretty much all system tools (including `echo`) will crap out on segmentation faults. In general, no software can cope with newer versions of libraries without extra modifications.

The solution might be to run Postgre in some sort of virtual environment. However, that is not among my Linux skills yet and even then, it's a bit of a hassle. Another solution is static compilation (embeds the referenced libraries into the binaries) but Entware's `gcc` doesn't support that. In short, we've hit a deadlock of sorts, with the most obvious way out being cross-compilation.

To complete the explanation, [this](https://github.com/SkyCrawl/QColdsweat/blob/master/shared/install-postgre-9.5.5.sh) was my installation process.