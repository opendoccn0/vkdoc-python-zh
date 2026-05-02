# File: rust/src/bootstrap/bootstrap.py
def unpack(tarball, tarball_suffix, dst, verbose=False, match=None):
"""Unpack the given tarball file"""
eprint("extracting", tarball)
fname = os.path.basename(tarball).replace(tarball_suffix, "")
with contextlib.closing(tarfile.open(tarball)) as tar:
for member in tar.getnames():
if "/" not in member:
continue
name = member.replace(fname + "/", "", 1)
if match is not None and not name.startswith(match):
continue
name = name[len(match) + 1:]
dst_path = os.path.join(dst, name)
if verbose:
eprint("  extracting", member)
tar.extract(member, dst)
src_path = os.path.join(dst, member)
if os.path.isdir(src_path) and os.path.exists(dst_path):
continue
shutil.move(src_path, dst_path)
shutil.rmtree(os.path.join(dst, fname))
```

Here, `tarfile.open(tarball)` opens the tarball file. Wrapping this statement with `contextlib.closing()` ensures that the file is closed automatically when the processing is done, even if exceptions occur within the `with` block.

### redirect_stdout

The `redirect_stdout` context manager allows us to temporarily redirect the standard output (stdout) to a file-like object. This is useful for capturing output or redirecting it to a different stream.

The snippet below from *Perfetto* uses `redirect_stdout` to write to a file:

```
