# 检查环境质量

```python
if ((env_data["dust_concentration"] > MAX_DUST) or
    (env_data["temperature"] > MAX_TEMP) or
    (env_data["air_quality"] == AIR_POOR) or
    (env_data["air_quality"] == AIR_ERR)):
    #pylint: disable=unused-variable
    for i in range(0, WARNING_BEEPS):
        oled_write(oled, 3, 7, "环境不正常")
        beep(0.250)
        time.sleep(0.250)
        oled_write(oled, 3, 7, "          ")
        time.sleep(0.250)
```