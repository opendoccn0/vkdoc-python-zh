# 找到温度节点，然后获取其中的值属性
temperatureInfo =  tree.find('temperature')
degrees = temperatureInfo.attrib['value']
return float(degrees)

