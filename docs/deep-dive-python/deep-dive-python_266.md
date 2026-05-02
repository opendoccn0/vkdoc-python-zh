# 文件: pyglossary/plugins/sql.py
class Writer:
def write(self) -> "Generator[None, EntryType, None]":
newline = self._newline
fileObj = self._file
def fixStr(word: str) -> str:
return word.replace("'", "''").replace("\r", "").replace("\n", newline)
_id = 1
while True:
entry = yield
if entry is None:
break
if entry.isData():
