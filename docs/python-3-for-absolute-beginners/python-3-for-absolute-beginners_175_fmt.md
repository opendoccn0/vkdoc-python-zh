# 将它们集中放在一处，便于编辑和故障排除。

```python
filename_format = re.compile(".+?\.py")

version_format = re.compile("[\"']?(?:[0-9]+?\.)?[0-9]+?\.[0-9]+?[\"']?") status_format = re.compile("\"'[\"']") date_format = re.compile("[\"'][0-3][0-9]-[01][0-9]-[0-9]{4}[\"']") email_format = re.compile("[\"'].+?@.+\..+?[\"']") todo_format = re.compile("^\s*?#\s*?(TODO|todo|FIXME|fixme):?\s*?(.+)")
```