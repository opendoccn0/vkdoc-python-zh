# 文件：amaranth/lib/wiring.py
class MarkupMeta(StructMeta):
def __new__(mcls, name, bases, dct, ns=None, **kwargs):
cls = super().__new__(mcls, name, bases, dct, **kwargs)
cls._markup_ns = ns
ns_name = [name]
for base in cls.__mro__:
try:
base_ns = base._markup_ns
except AttributeError:
pass
else:
if base_ns is not None:
ns_name.append(base_ns)
cls._markup_name = '.'.join(reversed(ns_name))
cls._markup_name_safe = '_'.join(reversed(ns_name))
return cls
def __init__(cls, name, bases, dct, ns=None, **kwargs):
super().__init__(name, bases, dct, **kwargs)
def __instancecheck__(cls, inst):
