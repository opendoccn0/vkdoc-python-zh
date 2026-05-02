# 文件: ml-agents/mlagents/trainers/buffer.py
class AgentBuffer(MutableMapping):
def sample_mini_batch(
self, batch_size: int, sequence_length: int = 1
) -> "AgentBuffer":
"""
从随机起始点和结束点创建一个迷你批次。
:param batch_size: 要提取的元素数量。
:param sequence_length: 要采样的序列长度。
要采样的序列数量将是 batch_size/sequence_length。
"""
num_seq_to_sample = batch_size // sequence_length
mini_batch = AgentBuffer()
buff_len = self.num_experiences
num_sequences_in_buffer = buff_len // sequence_length
start_idxes = (
np.random.randint(num_sequences_in_buffer, size=num_seq_to_sample)
* sequence_length
)  # 采样随机序列起始点
for key in self:
buffer_field = self[key]
mb_list = (buffer_field[i : i + sequence_length] for i in start_idxes)
