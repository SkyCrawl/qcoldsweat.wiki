This guide is specific for:
* QNAP devices,
* MariaDB database included in the firmware (QTS),
* and `phpMyAdmin` (respective administration tool).

But it should be easily adaptable for other devices, databases or administration tools. It also assumes that you've made yourself familiar with [QColdsweat's folder structure](https://github.com/SkyCrawl/QColdsweat/wiki).

__WARNING!!!__  

1. As pointed out below, Coldsweat currently only supports MySQL 5.5. At the time of writing, that means MariaDB v5.5.54 (but higher versions have already been released for MySQL 5.6 and 5.7).
2. QTS already includes MariaDB but it is not clear which version. For example, QTS 4.2.3 (build 20170213) includes MariaDB v5.5.51 for TS-251 and MariaDB v5.5.44 for TS-212. It means that QNAP upgrades the included MariaDB pretty much at will, which in turn means that QColdsweat may stop working after virtually any QTS upgrade. In extreme cases, even your databases might become corrupted with the upgrade. With that in mind, I urge anyone taking this route to regularly [backup their databases](https://mariadb.com/kb/en/mariadb/backup-and-restore-overview/), unless installing one's own MySQL or [PostgreSQL](https://github.com/SkyCrawl/QColdsweat/wiki/Befriend-QColdsweat-with-a-PostgreSQL-database) database is preferred.
3. I think you won't be able to install MariaDB from source on 32-bit machines because of CMAKE dependency. At the very least, I didn't succeed. But 64-bit machines should be fine.

## Step 1: open the web console of your QNAP

1. Login. Go to "Control Panel -> Application Servers -> Server SQL".
2. Enable this service and allow "TCP/IP networking". Feel free to set a non-standard port if you like.
3. Hit the `Reinitialize root password` and `Reinitialize database` buttons.
4. There's also an offer to install `phpMyAdmin` - do that.

## Step 2: open phpMyAdmin

1. Login as `root`, with `admin` as password.
2. __IMPORTANT__: Go to the "SQL" tab and run the following SQL query to change the default password): `SET PASSWORD FOR root@localhost = PASSWORD('<your-new-password>');`
3. __OPTIONAL__: as pointed out [here](http://stackoverflow.com/a/21158741), set the default storage engine to `InnoDB` (by default, `MyISAM`). [Here is why](https://dev.mysql.com/doc/refman/5.7/en/storage-engines.html).
4. Go to the "User accounts" tab and create a new password-enabled localhost user named `coldsweat`. Leave the `Create database with same name and grant all privileges` option unchecked. Apply priveleges as shown [here](https://www.dropbox.com/s/bu914ig0a3xgu67/coldsweat-mysql-user-priv.png?dl=0).
5. Go to the "Databases" tab and create a new database named `coldsweat`. Set the appropriate `utf8mb4` localized encoding. For me, it was `utf8mb4_czech_ci`.
6. Go to the "User accounts" tab again and click on "Edit privileges" for the newly created `coldsweat` user. Switch to the "Database" tab in this view and grant the user privileges over database `coldsweat`.
7. __OPTIONAL__: if you go to the "Import" tab, that's where you can initialize the `coldsweat` database with data (e.g. after you convert your SQLite database into an ".sql" script, see [here](https://github.com/SkyCrawl/QColdsweat/wiki/Guide-to-migrating-your-SQLite-to-a-MySQL-like-database)).

## Step 3: SSH into your QNAP

And install [python-mysql](https://pypi.python.org/pypi/MySQL-python):

```
opkg install python-mysql
```

Coldsweat uses this module to communicate with MySQL-like databases. At the time of writing, latest version of the module is `1.2.5-1` and is compatible with:
* Python 2.7.x.
* MySQL 3.23 through 5.5.

## Step 4: SSH (or sFTP) into your QNAP

Edit `<data-folder>/config`:

1. Prepend the `connection_url: sqlite:////home/coldsweat/database` line with a semicolon (comment it).
2. Replace the `;connection_url: mysql://username:password@localhost/coldsweat` line with `connection_url: mysql://coldsweat:<your-new-password>@127.0.0.1/coldsweat`.

## Step 4: restart the QPKG

Equivalent to disable/enable in App Center.
