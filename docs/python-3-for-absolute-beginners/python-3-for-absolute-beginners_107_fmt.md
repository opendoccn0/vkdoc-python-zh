# 设置常量数据。

```python
stock = {'shield':(15,25,50),
         'sword':(60,60,50),
         'dagger':(25,40,60),
         'halberd':(80,75,40),
         'club':(15,40,40),
         'flail':(50,60,55),
         'hammer':(99,100,40),
         'cuirass':(30,50,20),
         'armour':(101,100,0),
         'lantern':(10,5,30),
         'pole':(10,5,50),
         'rope':(10,5,70)}

armour_types = set(['shield','cuirass','armour'])

hits = ('hits','bashes','smites','whacks',
        'shreds','mutilates','lacerates','annihilates')

misses = ('misses', 'nearly hits', 'fails to connect with',
          'swipes wildly at', 'flails ineffectually at',
          'gets nowhere near', 'nearly decapitates themself instead of',
          'hits themself on the foot, to the amusement of')

damage_report = ('small insult','flesh wound','deep slash','ragged gash',
                 'savage laceration','fractured rib-cage',
                 'smashed-up face','split skull')

life_changing = ('a scar.','bruising.','serious blood-loss.',
                 'total debilitation.', 'chronic concussion.','a severed limb.',
                 'multiple fractures.','an amputated head.')
```