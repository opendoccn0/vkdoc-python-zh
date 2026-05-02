# 如果文件是图片，则将其包含在列表中，否则跳过它

piclist = ''

for fname in files:

if fname.find('.jpg') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

if fname.find('.JPG') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

if fname.find('.png') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

if fname.find('.PNG') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

章节 3 使用 Cgi 和 python

if fname.find('.gif') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

if fname.find('.GIF') >= 0:

piclist = piclist + ' <option value="' +

'/book/pictures/' +

fname + '">' + fname +

'</option>\n'

continue

pagedict['pictures'] = piclist

asctime = time.asctime()

parts = asctime.split()

pagedict['year'] = parts[4]

