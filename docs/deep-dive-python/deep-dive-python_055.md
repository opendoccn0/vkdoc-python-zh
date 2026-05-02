# 文件：OpenMetaData/ingestion/src/metadata/utils/ssl_manager.py
class SSLManager:
"SSL Manager to manage SSL certificates for service connections"
...
@singledispatchmethod
def setup_ssl(self, connection):
raise NotImplementedError(f"Connection {type(connection)} type not supported")
@setup_ssl.register(MysqlConnection)
@setup_ssl.register(DorisConnection)
def _(self, connection):
