`trac.ini` add:

```
[components]
csvplugin.* = enabled

[mimeviewer]
mime_map = text/comma-separated-values:csv,text/csv:csv
```

If there already is `mime_map`, append the right side with a comma
