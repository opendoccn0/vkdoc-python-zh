# 创建 XML 结构
root = ET.Element('fruits')
fruit1 = ET.SubElement(root, 'fruit')
fruit1.set('name','apples')
home1 = ET.SubElement(fruit1, 'location')
home1.set('type','home')
amount_home1 = ET.SubElement(home1, 'amount')
amount_home1.text = '14'
shop1 = ET.SubElement(fruit1, 'location')
shop1.set('type','shop')
amount_shop1 = ET.SubElement(shop1, 'amount')
amount_shop1.text = '6'
fruit2 = ET.SubElement(root, 'fruit')
fruit2.set('name','pears')
home2 = ET.SubElement(fruit2, 'location')
amount_home2 = ET.SubElement(home2, 'amount')
amount_home2.text = '11'
home2.set('type','home')
shop2 = ET.SubElement(fruit2, 'location')
shop2.set('type','shop')
amount_shop2 = ET.SubElement(shop2, 'amount')
amount_shop2.text = '8'
