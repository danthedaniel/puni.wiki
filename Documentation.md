# Note

```python
from puni import Note
```

The `Note` class provides an abstraction over the raw JSON objects stored in the usernotes wiki page.

The `Note` class is instantiated with the following signature:

```python
def __init__(self, user, note, subreddit=None, mod=None, link='', warning='none', note_time=int(time.time())):
```

**Arguments:**
* `user`: the username of the user the note is attached to (str)
* `note`: the message attached to the note (str)
* `subreddit`: the subreddit the note comes from (str or PRAW Subreddit object)
* `mod`: the username of the moderator that created the note (str)
* `link`: the URL associated with the note. This can be a full reddit URL or usernote's shorthand format (str)
* `warning`: the type of warning. The value supplied must be one of the values in Note.warnings (str)
* `time`: a UNIX epoch timestamp in seconds (int)

## Instance Methods

### `full_url`

```python
def full_url(self):
```

**Returns** - A string of the form `https://reddit.com/...`

# UserNotes


```python
from puni import UserNotes
```

The `UserNotes` class provides methods for common usernotes operations. It maintains a cached copy of the usernotes as a `dict` in the instance variable `cached_json`.

The `UserNotes` class is instantiated with the following signature:

```python
def __init__(self, r, subreddit, lazy_start=False):
```

**Arguments**:
* `r`: The PRAW Reddit instance
* `subreddit`: The subreddit that holds the targeted usernotes wiki page (PRAW Subreddit object)
* `lazy_start`: Whether to fetch the usernotes data immediately upon object instantiation (bool)

## Instance Methods

### `get_users`

**Arguments**:
* `lazy`: When true, changes made will not be reflected in the usernotes wiki page, only the usernotes cache will be updated (bool)

**Returns**: A list of users with usernotes (list of str)

### `get_notes`

Looks up and returns the usernotes belonging to a specified user

**Arguments**:
* `user`: The username of a reddit user (str)
* `lazy`: When true, changes made will not be reflected in the usernotes wiki page, only the usernotes cache will be updated (bool)

**Returns**: A list of the users's notes (list of `Note` objects)

### `add_note`

**Arguments**:
* `note`: The note to add to the usernotes wiki page (`Note`)
* `lazy`: When true, changes made will not be reflected in the usernotes wiki page, only the usernotes cache will be updated (bool)

### `remove_note`

Removes a single note from the usernotes store. If the user has no more notes left afterwards, the user is completely removed from the note store.

**Arguments**:
* `username`: The username of a reddit user with a note (str)
* `index`: The index of the note (e.g. If deleting a user's first note, this should be 0) (int)
* `lazy`: When true, changes made will not be reflected in the usernotes wiki page, only the usernotes cache will be updated (bool)

### `remove_user`

Removes a user and all of their notes from the usernote store.

**Arguments**:
* `username`: The username of a reddit user with a note (str)
* `lazy`: When true, changes made will not be reflected in the usernotes wiki page, only the usernotes cache will be updated (bool)

---

*These methods are not part of `puni`'s public API.*

### `get_json`

**Returns**: The decompressed usernotes object (dict)

### `set_json`

This method compresses and sends the current cached json data (which is kept in an instance variable named `cached_json`) to reddit. This method is called automatically after method calls that update the internal usernotes store (unless they are specified as "lazy").

**Arguments**:
* `reason`: This will show up in the wiki edit history (str)
* `new_page`: Whether the page needs to be created instead of updated (bool)