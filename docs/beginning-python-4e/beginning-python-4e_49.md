# 这些填充代表图像中无香蕉的部分。如果重量移动到这些区域，则不构成击中（或者说，更确切地说，是挤压）：
self.pad_top = config.banana_pad_top
self.pad_side = config.banana_pad_side
def update(self):
"""
将香蕉的中心 x 坐标设置为当前鼠标 x 坐标，然后使用 rect 方法 clamp 确保香蕉保持在允许的运动范围内。
"""
self.rect.centerx = pygame.mouse.get_pos()[0]
self.rect = self.rect.clamp(self.area)
def touches(self, other):
"""
确定香蕉是否接触另一个精灵（例如，一个重量）。除了使用 rect 方法 colliderect 之外，首先计算一个新的矩形（使用 rect 方法 inflate 与侧边和顶部填充），不包括香蕉顶部和侧面的“空”区域。
"""
