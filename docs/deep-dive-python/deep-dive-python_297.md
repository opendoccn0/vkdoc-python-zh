# 文件：alphamissense/data/parsers.py
def remove_empty_columns_from_stockholm_msa(stockholm_msa: str) -> str:
"""从 Stockholm MSA 中删除空列（仅包含破折号）。"""
processed_lines = {}
unprocessed_lines = {}
for i, line in enumerate(stockholm_msa.splitlines()):
if line.startswith("#=GC RF"):
...
mask = []
for j in range(len(first_alignment)):
for _, unprocessed_line in unprocessed_lines.items():
prefix, _, alignment = unprocessed_line.rpartition(" ")
if alignment[j] != "-":
mask.append(True)
break
else:  # 每行都包含破折号 - 空列。
mask.append(False)
