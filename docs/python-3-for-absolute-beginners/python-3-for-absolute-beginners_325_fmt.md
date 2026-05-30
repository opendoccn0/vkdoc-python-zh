# 隐式引发的错误及其 "context"

```python
print("Implicit chain:")

im_ch = return_implicit_chain()

print(im_ch.__repr__())

print(im_ch.__context__)
```