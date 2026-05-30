# 我们的自定义异常

```python
class SecurityError(Exception):
    """家庭安全的标准错误"""
    pass

class SecurityNotCertain(SecurityError):
    """当安全无法保证时引发的异常"""
    pass

class BuildingIntegrityError(SecurityError):
    """当门打开时引发的异常"""
    pass

class MotionDetectedError(SecurityError):
    """当检测到移动时引发的异常"""
    pass

def get_report(file = 'report.txt'):
    """获取房屋安全状态的报告"""
```