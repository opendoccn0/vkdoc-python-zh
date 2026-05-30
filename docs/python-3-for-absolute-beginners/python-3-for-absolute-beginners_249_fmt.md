# 输出角色属性表。

`rpcharacter_sheet = """`

```
<~~==|#|==~~++**\@/**++~~==|#|==~~>

{_name!s}

{_race!s}, {_gender!s}

{_desc!s}

<~~==|#|==~~++**\@/**++~~==|#|==~~>

力量: {_strength: <2} 生命: {_life: <3}

智力: {_brainz: <2} 魔法: {_magic: <3}

速度: {_speed: <2} 防护: {_prot: <3}

魅力: {_charm: <2} 金币: {_gold: >7}

<~~==|#|==~~++**\@/**++~~==|#|==~~>

::装备::

{0!s}
```

`""".format(self.strInv(), **vars(self))`

`return rpcharacter_sheet`

Download at WoweBook.Com

## 第 9 章 ■ 类

`def __len__(self):`