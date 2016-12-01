Work under progress :).

__OUTDATED:__
This guide is specific for QNAP devices, the MariaDB database included in its firmware (QTS) and `phpMyAdmin` (respective administration tool) but can easily be adapted for other databases and administration tools.

Prerequisites:

1. Make yourself familiar with [ColdsweatQPKG's folder structure](https://github.com/SkyCrawl/coldsweat-qpkg/wiki).
2. Coldsweat uses the [python-mysql](https://pypi.python.org/pypi/MySQL-python) module to communicate with MySQL-like databases and at the time of writing, the following versions are supported:
    * Python 2.7.x.
    * MySQL 3.23 through 5.5.

__DANGER!!!__  
Since the target database is included in QNAP's firmware, they can decide to upgrade it at any time. This means that ColdsweatQPKG may stop working after the upgrade (latest QTS 4.2.2 already includes MariaDB 5.3 + MySQL 5.5 - see compatibility above), and in extreme cases, the database might become corrupted. With that in mind, I urge anyone taking this route to regularly [backup their database](https://mariadb.com/kb/en/mariadb/backup-and-restore-overview/), unless installing one's own MySQL or [PostgreSQL](https://github.com/SkyCrawl/coldsweat-qpkg/wiki/Befriend-Coldsweat-with-a-PostgreSQL-database) database is preferred.

## Step 1: open the web console of your QNAP

1. Login. Go to "Control Panel -> Application Servers -> Server SQL".
2. Enable this service and allow "TCP/IP networking". Feel free to set a non-standard port if you like.
3. Hit the `Reinitialize root password` and `Reinitialize database` buttons.
4. There's also an offer to install `phpMyAdmin` - do that.

## Step 2: open phpMyAdmin

1. Login as `root`, with `admin` as password.
2. __IMPORTANT__: Go to the "SQL" tab and run the following SQL query to change the default password): `SET PASSWORD FOR root@localhost = PASSWORD('<your-new-password>');`
3. Go to the "User accounts" tab and create a new password-enabled localhost user named `coldsweat`. Leave the `Create database with same name and grant all privileges` option unchecked. Apply priveleges as shown [here](https://www.dropbox.com/s/bu914ig0a3xgu67/coldsweat-mysql-user-priv.png?dl=0).
4. Go to the "Databases" tab and create a new database named `coldsweat`. Set the appropriate `utf8mb4` localized encoding. For me, it was `utf8mb4_czech_ci`.
5. Go to the "User accounts" tab again and click on "Edit privileges" for the newly created `coldsweat` user. Switch to the "Database" tab in this view and grant the user privileges over database `coldsweat`.
6. __OPTIONAL__: if you go to the "Import" tab, that's where you can initialize the `coldsweat` database with data (e.g. after you convert your SQLite database into an ".sql" script, see [here](https://github.com/SkyCrawl/coldsweat-qpkg/wiki/Guide-to-migrating-your-SQLite-to-a-MySQL-like-database)).

## Step 3: SSH (or sFTP) into your QNAP

Edit `<data-folder>/config`:

1. Prepend the `connection_url: sqlite:////home/coldsweat/database` line with a semicolon (comment it).
2. Replace the `;connection_url: mysql://username:password@localhost/coldsweat` line with `connection_url: mysql://coldsweat:<your-new-password>@127.0.0.1/coldsweat`.

## Step 4: restart the QPKG

Equivalent to disable/enable in App Center.
