# 计算打击造成的伤害

`damage`, `potential_damage` = `self.damage(attacker, target, velocity)` if `damage` > `self._dam_max`:

`self._dam_max` = `damage`

elif `damage` < `self._dam_min`:

`self._dam_min` = `damage`