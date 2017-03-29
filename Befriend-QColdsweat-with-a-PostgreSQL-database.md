__WORK UNDER PROGRESS:__  
Consider this page only a draft for now. Don't take it too seriously.

<https://www.postgresql.org/docs/9.6/static/sql-createdatabase.html>  
<https://www.postgresql.org/docs/9.6/static/app-createuser.html>  
<https://www.postgresql.org/docs/9.6/static/bookindex.html>  
<http://stackoverflow.com/questions/1471571/how-to-configure-postgresql-for-the-first-time>  
<http://stackoverflow.com/questions/2172569/how-do-i-login-and-authenticate-to-postgresql-after-a-fresh-install>
<https://www.adminer.org/>
<https://github.com/vrana/adminer/>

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
<https://www.postgresql.org/docs/9.6/static/server-start.html>

Eventually, we'll have to change Coldsweat's config, like [this](https://github.com/SkyCrawl/QColdsweat/wiki/Befriend-QColdsweat-with-a-MySQL-like-database#step-4-ssh-or-sftp-into-your-qnap).

## Off-topic: a note to installing from source

When we SSH into our QNAP and execute `gcc -print-search-dirs`, we will see:
```
install:
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/

programs: =
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i386-linux-gnu/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/bin/i486-openwrt-linux-gnu/6.3.0/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/bin/i386-linux-gnu/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/bin/

libraries: =
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i386-linux-gnu/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/lib/i486-openwrt-linux-gnu/6.3.0/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/lib/i386-linux-gnu/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../../i486-openwrt-linux-gnu/lib/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../i486-openwrt-linux-gnu/6.3.0/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../i386-linux-gnu/
/share/CACHEDEV1_DATA/.qpkg/Entware-ng/bin/../lib/gcc/i486-openwrt-linux-gnu/6.3.0/../../../
/lib/i486-openwrt-linux-gnu/6.3.0/
/lib/i386-linux-gnu/
/lib/
/usr/lib/i486-openwrt-linux-gnu/6.3.0/
/usr/lib/i386-linux-gnu/
/usr/lib/
```

This means that Entware's GCC tries to compile against its own set of shared (dynamic) libraries first, and only then against the system's. Hardly surprising. However, because paths towards the libraries are not embedded inside the compiled software:
```
$ ldd ./postgres 
    linux-gate.so.1 =>  (0xf7746000)
    libdl.so.2 => /lib/libdl.so.2 (0xf7739000)
    libm.so.6 => /lib/libm.so.6 (0xf7713000)
    libgcc_s.so.1 => /lib/libgcc_s.so.1 (0xf7708000)
    libc.so.6 => /lib/libc.so.6 (0xf75d5000)
    /lib/ld-linux.so.2 (0xf7747000)
```

every required library is looked up and loaded at runtime, again and again. Problem is, when we launch the compiled database for example, the system linker is used. It is completely independent of Entware and quite logically, it prefers system libraries (it doesn't even see Entware's). But system libraries are VERY old (at least, QTS's GLIBC is leaps and bounds behind Entware's) and that's why we'll likely see an error related to GLIBC. The database was compiled against a much newer version than the one provided at runtime. In general, no software can cope with that.

Now, if you're like me and get the "brilliant" idea of making QNAP's linker prefer Entware's libraries, do yourself a favor and just **DON'T**. You see, QTS's system tools are compiled against system libraries, and **DYNAMICALLY**. If you make the unspeakable change, pretty much all system tools (including `echo`) will crap out on segmentation faults. And even if you're clever enough to append paths to Entware's libraries to the end of (`/etc/ld.so.conf`), you'll be disappointed nevertheless. Despite QNAP's linker should respect the order in which paths are defined (just like any other linker does), it simply doesn't :).

In theory, I can see multiple solutions:
1. Static compilation (embeds the referenced libraries into the compiled software so they don't have to be looked up at runtime). Problem is, Entware doesn't support that and probably never will. This is a no-go.
2. Cross-compilation. Ugh... is there really no other way?
3. Modification of Entware's linker, prior to compilation:
```
$ ld --help
Usage: ld [options] file...
Options:
  -d, -dc, -dp                Force common symbols to be defined
  -E, --export-dynamic        Export all dynamic symbols
  --no-export-dynamic         Undo the effect of --export-dynamic
  -h FILENAME, -soname FILENAME
                              Set internal name of shared library
  -I PROGRAM, --dynamic-linker PROGRAM
                              Set PROGRAM as the dynamic linker to use
  --no-dynamic-linker         Produce an executable with no program interpreter header
  -l LIBNAME, --library LIBNAME
                              Search for library LIBNAME
  -L DIRECTORY, --library-path DIRECTORY
                              Add DIRECTORY to library search path
  --sysroot=<DIRECTORY>       Override the default sysroot location
  -M, --print-map             Print map file on standard output
  --no-undefined              Do not allow unresolved references in object files
  --allow-shlib-undefined     Allow unresolved references in shared libraries
  --no-allow-shlib-undefined  Do not allow unresolved references in shared libs
  -nostdlib                   Only use library directories specified on
                                the command line
  --print-sysroot             Print current sysroot
  -rpath PATH                 Set runtime shared library search path
  -rpath-link PATH            Set link time shared library search path
```
4. Launching the database in some sort of virtual environment. Not among my Linux skills yet and even then, it's a huge bother that may not work on QNAP or some models, at least.
5. Modification of all compiled binary tools and libraries to reference shared library by absolute paths. This is a terrible bother too.
6. Temporary modification of the `LDFLAGS` environmental variable (to override library search path order in a manner independent of actual linker used). I can confirm this works, and quite well actually.

In my [installation script](https://github.com/SkyCrawl/QColdsweat/blob/master/shared/install-postgre-9.5.5.sh) (still unfinished), I used the last solution.
