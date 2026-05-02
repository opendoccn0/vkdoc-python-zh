#  文件: redash/handlers/embed.py
from flask import request
from flask_login import current_user, login_required
from redash.handlers import routes
from redash.handlers.base import (
org_scoped_rule,
record_event,
)
from redash.handlers.static import render_index
from redash.security import csp_allows_embeding
@routes.route(
org_scoped_rule("/embed/query//visualization/"),
methods=["GET"],
)
@login_required
@csp_allows_embeding
def embed(query_id, visualization_id, org_slug=None):
    record_event(
        current_org,
        current_user._get_current_object(),
        {
            "action": "view",
            "object_id": visualization_id,
            "object_type": "visualization",
            "query_id": query_id,
            "embed": True,
            "referer": request.headers.get("Referer"),
        },
    )
    return render_index()
```

在这里，多个装饰器被嵌套或链式应用于 `embed` 函数，以扩展其功能。`@routes.route` 分配了一个 *redash* 路由 URL，`@login_required` 强制用户登录才能访问此路由，而 `@csp_allows_embeding` 将为此路径设置内容安全策略。



## 带参数的装饰器

带参数的装饰器可以接受额外的参数，这些参数可以用来自定义装饰器的行为。

以下是从 *Flask AppBuilder* 中摘取的一个示例，其中装饰器函数本身接受参数：

```
