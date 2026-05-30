# recv - 服务器回合

`s.recv(1024, socket.MSG_WAITALL)`

`data = s.recv(1024, socket.MSG_WAITALL)`

`print(data)`

`start_num = 7 - data[2]`

`end_num = 7 - data[4]`