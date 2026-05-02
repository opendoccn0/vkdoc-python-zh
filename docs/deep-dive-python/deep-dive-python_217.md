# 文件：rich/rich/_ratio.py
import sys
from typing import List, Optional, Sequence
if sys.version_info >= (3, 8):
from typing import Protocol
else:
from typing_extensions import Protocol  # pragma: no cover
class Edge(Protocol):  #  List[int]:
"""将总空间分割以满足大小、比例和最小大小约束。”
...
