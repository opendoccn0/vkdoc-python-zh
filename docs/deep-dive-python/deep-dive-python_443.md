# File: opencv/samples/python/common.py
@contextmanager
def Timer(msg):
print(msg, '...',)
start = clock()
try:
yield
finally:
print("%.2f ms" % ((clock()-start)*1000))
```

### Patching

Context managers can be used to patch the environment during its execution context. This can be used in testing scenarios or use cases where a temporary modification of behavior is required.

Given below is an example of such a usage from *spacy*:

```
