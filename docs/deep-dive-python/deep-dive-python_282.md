# 文件：label_studio/core/bulk_update_utils.py
def bulk_update(
objs,
meta=None,
update_fields=None,
exclude_fields=None,
using="default",
batch_size=None,
pk_field="pk",
):
...
if pk_field == "pk":
pk_field = meta.get_field(meta.pk.name)
else:
pk_field = meta.get_field(pk_field)
connection = connections[using]
query = UpdateQuery(meta.model)
compiler = query.get_compiler(connection=connection)
...
lenpks = 0
for objs_batch in grouper(objs, batch_size):
pks = []
parameters = defaultdict(list)
placeholders = defaultdict(list)
for obj in objs_batch:
pk_value, _ = _as_sql(obj, pk_field, query, compiler, connection)
pks.append(pk_value)
...
parameters = flatten(parameters.values(), types=list)
parameters.extend(pks)
n_pks = len(pks)
del pks
...
in_clause = '"{pk_column}" in ({pks})'.format(
pk_column=pk_field.column,
pks=", ".join(itertools.repeat("%s", n_pks)),
)  # --> (1) 使用 repeat()
sql = "UPDATE {dbtable} SET {values} WHERE {in_clause}".format(  # nosec
dbtable=dbtable,
values=values,
in_clause=in_clause,
)
del values
lenpks += n_pks
connection.cursor().execute(sql, parameters)
return lenpks
```

如注释（1）所示，`itertools.repeat()` 函数在此代码中使用，以生成用于 SQL 查询参数的占位符序列。在此处，`itertools.repeat("%s", n_pks)` 用于创建重复 `n_pks` 次的占位符字符串（`%s`）。然后，此字符串用于 SQL 查询的 `in_clause` 中，以匹配要更新的对象的键（`pks`）。在执行查询时，每个 `%s` 将被替换为实际的键值。

以下是如何在此上下文中使用 `itertools.repeat()` 的简化示例：

```
import itertools
