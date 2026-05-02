# 文件：posthog/models/person/util.py
def bulk_create_persons(persons_list: list[dict]):
    persons = []
    person_mapping = {}
    for _person in persons_list:
        with ExitStack() as stack:
            if _person.get("created_at"):
                stack.enter_context(freeze_time(_person["created_at"]))
            persons.append(Person(**{key: value for key, value in _person.items() if key != "distinct_ids"}))
        inserted = Person.objects.bulk_create(persons)
        person_inserts = []
        distinct_ids = []
        distinct_id_inserts = []
        for index, person in enumerate(inserted):
            for distinct_id in persons_list[index]["distinct_ids"]:
                distinct_ids.append(
                    PersonDistinctId(
                        person_id=person.pk,
                        distinct_id=distinct_id,
                        team_id=person.team_id,
                    )
                )
            distinct_id_inserts.append(f"('{distinct_id}', '{person.uuid}', {person.team_id}, 0, 0, now(), 0, 0)")
        person_mapping[distinct_id] = person
        created_at = now().strftime("%Y-%m-%d %H:%M:%S.%f")
        timestamp = now().strftime("%Y-%m-%d %H:%M:%S")
        person_inserts.append(
            f"('{person.uuid}', '{created_at}', {person.team_id}, '{json.dumps(person.properties)}', {'1' if person.is_identified else '0'}, '{timestamp}', 0, 0, 0)"
        )
        PersonDistinctId.objects.bulk_create(distinct_ids)
        sync_execute(INSERT_PERSON_BULK_SQL + ", ".join(person_inserts), flush=False)
        sync_execute(
            BULK_INSERT_PERSON_DISTINCT_ID2 + ", ".join(distinct_id_inserts),
            flush=False,
        )
        return person_mapping
```

在 `bulk_create_persons` 函数中，`ExitStack` 用于管理创建的每个人员的 `created_at` 字段的时间冻结上下文。如果人员数据中存在 `created_at` 字段，则使用 `freeze_time` 上下文管理器从 `freezegun` 库来模拟当前时间。这对于测试或确保 `created_at` 时间戳与提供的数据一致非常有用。

如果 `_person` 字典包含 `created_at` 键，则使用 `freeze_time` 将当前时间设置为 `_person["created_at"]` 的值。通过使用 `ExitStack`，代码仅在 `created_at` 字段存在时动态进入 `freeze_time` 上下文。这避免了需要嵌套的 `with` 语句或复杂的条件逻辑。`stack.enter_context(freeze_time(_person["created_at"]))` 行确保在 `ExitStack` 管理的上下文中时间被冻结。一旦退出块，时间将自动解冻，确保时间操作不会影响代码的其他部分。

### AsyncExitStack

`AsyncExitStack` 是 `ExitStack` 的异步对应物。它提供相同的功能，但设计用于与异步上下文管理器一起使用。

下面的代码片段来自 *reflex* 展示了其用法：

```
