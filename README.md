# Ghanari Social Network

Ghanari is a command-line simulation of Twitter built with Python and MySQL. Users publish short posts called *avas*, follow accounts, reply to posts, and send direct messages. The Python client handles prompts and displays results. MySQL stored procedures decide which posts appear in a feed, who can interact with them, and how popular posts are ranked.

## Try it with the sample data

After setup, enter these commands one at a time in the Ghanari terminal. This walkthrough uses an ava already included in the database.

| Command | What to enter at the prompt | What to look for |
| --- | --- | --- |
| `sign up` | A first name, last name, new username, demo password, birth date (`YYYY-MM-DD`), and short bio | The client prints `success`. |
| `sign in` | Your new username and password | Subsequent commands act as this account. |
| `get user activity` | `neginnhs` | Find ava `1`, **my first tweet!** |
| `get like num` | `1` | The seeded post has **2 likes**. |
| `like`, then `get like num` | Enter `1` at each prompt | The count rises to **3**. |
| `follow`, then `get following activity` | Enter `neginnhs` when prompted by `follow` | The account’s posts appear in your feed, newest first. |

Enter `help` for the command list or `exit` to close the client.

## Run locally

You need Python 3, a running MySQL 8 server, and the `mysql` command-line client. The supplied dump was exported from MySQL 8.0.25. Run the following commands from the repository root in a macOS or Linux shell.

### 1. Initialize the database

Use a fresh local database. The dump recreates tables and loads sample accounts, posts, follows, and likes.

```bash
mysql -u root -p -e "CREATE DATABASE ghanari_messenger CHARACTER SET utf8mb4"
mysql -u root -p ghanari_messenger < database_exported_data.sql
```

Install the posting procedure separately. The command stops at the end of its definition because the source file includes a `DROP PROCEDURE` and example calls below it.

```bash
sed -n '1,/^delimiter ;/p' 'procedures/ارسال آوا_p.sql' | mysql -u root -p ghanari_messenger
```

### 2. Set up the Python client

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install mysql-connector-python prettytable
```

Open [ghanari_ui.py](ghanari_ui.py) and replace the existing `myDB = mysql.connector.connect(...)` block with the following. Enter a local MySQL account that can execute the stored procedures in `ghanari_messenger`. The client will prompt for its password at launch.

```python
from getpass import getpass

myDB = mysql.connector.connect(
    host="localhost",
    database="ghanari_messenger",
    user=input("MySQL username: "),
    password=getpass("MySQL password: "),
)
```

```bash
python ghanari_ui.py
```

Once the client prints `Welcome to Ghanari`, use `sign up` and `sign in` to create and select a social-network account.

## How it works

- **Publishing and replies.** `post ava` publishes up to 256 characters. Posts and replies share the `tweet` table. A reply references its parent through `comment_to`, which lets `get ava comments` retrieve the conversation.
- **Feeds and discovery.** `get following activity` shows posts from followed accounts in reverse chronological order. `get popular ava` counts likes and includes posts with zero likes. Both queries filter out authors who have blocked the viewer.
- **Direct messages.** `send message` accepts either text (`m`) or an existing ava ID (`a`). Recipients can list their senders and read messages from a selected account.
- **Account context.** Stored procedures identify the active user from the most recent entry in the shared login log. Use one client at a time when switching between demo accounts.

The [database export](database_exported_data.sql) contains the schema, sample records, and most stored procedures. The [procedures directory](procedures/) contains individual SQL definitions and development examples. The CLI lists `get hashtag ava` as a command, but its handler is empty.

## License

[MIT](LICENSE)
