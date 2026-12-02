What's new in 0.13.1
- Fixed: error messages could open behind another dialog, such as Drop database, and couldn't be seen. Errors now always show on top of every dialog.
- Fixed: when dropping a database fails, the Drop dialog closes and only the error shows.
- PostgreSQL: you can drop the database you have open. JarvisQL closes its own connections to it first, then drops it.
