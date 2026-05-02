# API 文档来自：http://openweathermap.org/API
API_KEY = 'xxxxxx'  # <- 替换为你的 API 密钥
def getInfo(city):
urlWithParams = 'http://api.openweathermap.org/data/2.5/weather?q='\
+ city + '&mode=xml' + '&APPID=' + API_KEY

