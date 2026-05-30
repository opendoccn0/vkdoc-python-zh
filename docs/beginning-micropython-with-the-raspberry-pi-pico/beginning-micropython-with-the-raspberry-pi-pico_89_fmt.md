# 获取数据

`env_data = air_quality.get_data()`

`oled_write(oled, 0, 0, "环境数据")`

`oled_write(oled, 0, 2, "温度: ")`

`oled_write(oled, 5, 2, "{:3.2f}C".format(env_data["temperature"]))`

`oled_write(oled, 0, 3, "气压: ")`

`oled_write(oled, 5, 3, "{:05.2f}hPa".format(env_data["pressure"]))`

`oled_write(oled, 0, 4, "粉尘: ")`

```
if env_data["dust_concentration"] == 0.0:
    oled_write(oled, 5, 4, "--         ")
else:
    oled_write(oled, 5, 4, "{:06.2f}%".format(env_data["dust_concentration"]))
```

`oled_write(oled, 0, 5, "空气质量: ")`

```
if env_data["air_quality"] in {AIR_ERR, AIR_POOR}:
    oled_write(oled, 5, 5, "差")
elif env_data["air_quality"] == AIR_FAIR:
    oled_write(oled, 5, 5, "良好")
elif env_data["air_quality"] == AIR_GOOD:
    oled_write(oled, 5, 5, "好")
else:
    oled_write(oled, 5, 5, "--       ")
```