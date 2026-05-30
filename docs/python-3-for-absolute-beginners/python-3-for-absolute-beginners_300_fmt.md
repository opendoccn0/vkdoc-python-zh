# 检查值是否符合安全预期

```python
try:
    if report[check] != "no":
        if check[0:9] == "door_open":
            raise BuildingIntegrityError("门已打开：{0}".format(check))
        elif check[0:9] == "motion_in":
            raise MotionDetectedError("检测到移动：{0}".format(check))
```