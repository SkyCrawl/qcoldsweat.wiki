Welcome to the coldsweat-qpkg wiki! Use the menu on the right to find the desired article.

Let's use this page as a common ground for the other Wiki pages. As such, we have to explain several things.

## ColdsweatQPKG's folder structure

ColdsweatQPKG uses two different file-system locations to store its files:

1. `/share/<static-data>/.qpkg/QColdsweat`
2. `/share/<static-data>/coldsweat`

As of this moment, we shall call the first `<application folder>`, and the second `<data-folder>`. The `<static-data>` folder is usually `MD0_DATA`, `HDA_DATA`, `CACHEDEV1_DATA` etc. If you don't know, the `find / -name "QColdsweat"` command will find the exact location for you.

## ColdsweatQPKG's log files

In total, there are three:

1. ColdsweatQPKG's installation log: `<application-folder>/install.log` or `/var/log/coldsweat-install-tmp.log`.
2. Coldsweat's log: `<data-folder/log-app`.
3. Web server's (access) log: `<data-folder/log-access`.
