# 所有批处理加载器的基类
def __init__(self, data_file: str, batch_size: int = 1):
self.data_file = data_file
self.batch_size = batch_size
self.header = None
@abstractmethod
def _get_reader(self, filename) -> List[Dict[str, str]]:
raise NotImplementedError
def add_to_batch(
self,
input_sample: Dict[str, Any],
batch: Optional[Dict[str, List[Any]]],
) -> Dict[str, List[Any]]:
"""
将字典类型输入添加到批次
"""
if not batch:
self.header = list(input_sample.keys())
batch = {key: [input_sample[key]] for key in self.header}
else:
for key in self.header:
batch[key].append(input_sample[key])
return batch
def pad_last_batch(self, batch):
"""
用最后添加的值填充批次
"""
if self.header and 0  Optional[Dict[str, Any]]:
