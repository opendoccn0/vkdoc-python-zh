# 这个视图将以安全方式提供服务

(r'^secure_data/$', 'secure_view', { 'SSL':True }, 'secure_view'),

