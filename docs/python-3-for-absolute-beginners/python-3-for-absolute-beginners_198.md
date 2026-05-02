# 填充一些空变量。

if not date_format.match(spellbook['date']):

spellbook['date'] = Now

if spellbook['author'] == '':

spellbook['author'] = spellbook['maintainer']

