# 'talker' 节点选择一个唯一的名称，以便多个 talker 可以同时运行。

`rospy.init_node('listener', anonymous=True)`

`rospy.Subscriber("chatter", String, callback)`