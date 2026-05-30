# 加密

`encryption_suite = AES.new(key, AES.MODE_CBC, iv)`

`cipher_text = encryption_suite.encrypt(b"Hello world!")`

`print(cipher_text)`