# 获取当前用户的购物车 ID，如果为空则设置新的一个

def *cart*id(request):

if request.session.get(CART_ID_SESSION_KEY,'') == '':

request.session[CART_ID_SESSION_KEY] = _generate*cart*id()

return request.session[CART_ID_SESSION_KEY]

def _generate*cart*id():

cart_id = ''

characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghij

klmnopqrstuvwxyz1234567890!@#$%^&*()'

cart_id_length = 50

for y in range(cart_id_length):

cart_id += characters[random.randint(0, len(characters)-1)]

return cart_id

