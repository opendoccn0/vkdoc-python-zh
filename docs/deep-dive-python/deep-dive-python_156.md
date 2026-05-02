# 文件: django/views/decorators/http.py
def require_http_methods(request_method_list):
"""
装饰器使视图只接受特定的请求方法。用法:: 
@require_http_methods(["GET", "POST"])
def my_view(request):
