# 验证用户输入

```python
profile['Name'] = name.capitalize()

profile['Desc'] = desc.capitalize()

gender = gender.lower()

if gender.startswith('f'):

    profile['Gender'] = 'female'

elif gender.startswith('m'):

    profile['Gender'] = 'male'

else:

    profile['Gender'] = 'neuter'

race = race.capitalize()

if race.startswith('P'):

    profile['Race'] = 'Pixie'

elif race.startswith('V'):

    profile['Race'] = 'Vulcan'

elif race.startswith('G'):

    profile['Race'] = 'Gelfling'

elif race.startswith('T'):

    profile['Race'] = 'Troll'

else:

    profile['Race'] = 'Goblin'
```