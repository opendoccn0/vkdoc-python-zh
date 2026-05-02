# 订单信息

date = models.DateTimeField(auto_now_add=True)

status = models.IntegerField(choices=ORDER_STATUSES, default=SUBMITTED)

ip_address = models.IPAddressField()

last_updated = models.DateTimeField(auto_now=True)

user = models.ForeignKey(User, null=True)

transaction_id = models.CharField(max_length=20)

