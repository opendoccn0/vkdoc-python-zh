# 如果方案、主机或端口与现有打开的连接不匹配，则打开一个新的 ConnectionPool。
pool = self.pools.get(pool_key)
if pool:
return pool
