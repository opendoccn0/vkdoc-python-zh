# 使用 Morsel 是至关重要的，这样就可以保留基于 cookie 版本的 coded_value
mrsl_val = cast("Morsel[str]", cookie.get(cookie.key, Morsel()))
mrsl_val.set(cookie.key, cookie.value, cookie.coded_value)
filtered[name] = mrsl_val
return filtered
```

在这段代码（注释 `(1)` 和 `(2)`）中，`itertools.accumulate` 用于生成所有可能匹配 cookie 的子域名和路径前缀。

对于域名，`itertools.accumulate` 与通过 “.” 分割的反向主机名以及一个 lambda 函数一起使用，该函数在元素之间使用 “.” 连接元素。这会生成所有可能匹配 cookie 的子域名。例如，如果主机名是 “[foo.​bar.​com](http://foo.bar.com)”，该函数将生成 “com”， “[bar.​com](http://bar.com)” 和 “[foo.​bar.​com](http://foo.bar.com)”。

同样，对于路径，`itertools.accumulate` 与通过 “/” 分割的请求 URL 路径以及一个 lambda 函数一起使用，该函数在元素之间使用 “/” 连接元素。这会生成所有可能匹配 cookie 的路径前缀。例如，如果路径是 “/foo/bar”，该函数将生成 “/foo” 和 “/foo/bar”。

然后使用这些累积结果来创建每个 (域名，路径) 对的组合，这些组合用于过滤 cookie。

## 批处理

`itertools` 中的 `batched` 函数用于将可迭代对象中的项目分组为固定大小的批次或块。该函数以懒惰的方式消耗输入可迭代对象，并在当前批次满或可迭代对象耗尽时立即产生结果。

以下是从 *CPython 的* `concurrent.futures` 模块中的示例，它使用了 `batched` 函数：

```
