# 如果超过一半，则需要额外购买两幅布料。

```python
print('\t\t\t\t\t\t', curtain_length < roll_width)

print('\t\t\t\t\t\t\t', curtain_width > roll_width)

if curtain_length < roll_width:
    total_length = (curtain_width * 2) / 100
elif curtain_width > roll_width:
    widths = int(curtain_width/roll_width)
    extra_material = curtain_width%roll_width
    if extra_material < (roll_width / 2):
        widths +=1
    if extra_material > (roll_width / 2):
        widths +=2
    print('\t\t\t', widths)
    total_length = (curtain_length * widths) / 100
else:
    total_length = (curtain_length * 2) / 100
    print('\t\t\t\t', round(total_length, 2))
```