


### Windows SpatialLite

- https://stackoverflow.com/questions/27907818/use-spatialite-extension-for-sqlite-on-windows

```
import sqlite3

conn = sqlite3.connect(":memory:")
conn.enable_load_extension(True)
conn.execute('SELECT load_extension("libspatialite-2.dll")')
```

gives

```
conn.execute("SELECT load_extension('libspatialite-2.dll')")
sqlite3.OperationalError: The specified module could not be found.
```


### windows

```
 .load mod_spatialite
```