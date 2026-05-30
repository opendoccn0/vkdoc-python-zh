# 加密

`encryption_suite = DES3.new(key, DES3.MODE_CBC, iv)`

`cipher_text = encryption_suite.encrypt(b"Hello world!")`

`print(cipher_text)`