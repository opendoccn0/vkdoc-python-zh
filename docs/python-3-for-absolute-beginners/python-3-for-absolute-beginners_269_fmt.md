# 使用 `ziply` 函数创建对战列表

`matches = ziply(list(range(0,len(players))))`

Download at WoweBook.Com

第 9 章 ■ 类

`trace("对战列表:", matches)`

`for attack, targ in matches:`

`winner = self.resolve_conflict(players[attack],\`

`players[targ])`

`if winner == False:`

`miss_counter += 1`

`if miss_counter > 6:`

`print("\n",\`

`players[attack].name, "和", players[targ].name, "宣布休战。\n")`

`return False`

`elif winner:`