# File: perfetto/tools/extract_linux_syscall_tables
def Main():
KSRC = "https://raw.githubusercontent.com/torvalds/linux/v6.7/"
response = urlopen(KSRC + "arch/x86/entry/syscalls/syscall_64.tbl")
syscalls["x86_64"] = parse_tlb(response.read().decode())
...
dst_file = os.path.join(
PROJECT_ROOT, "src", "kernel_utils", "syscall_table_generated.h"
)
tmp_file = dst_file + ".tmp"
print("Writing ", dst_file)
with open(tmp_file, "w") as f:
with contextlib.redirect_stdout(f):
print_tables()
os.rename(tmp_file, dst_file)
print("Running clang-format (might fail if depot_tools isn't in the PATH)")
os.system("clang-format -i " + dst_file)
if __name__ == "__main__":
sys.exit(Main())
```

The above script is used to extract Linux system call tables from the Linux kernel source code and write them to a file. The `contextlib.redirect_stdout` context manager is used here to redirect the output of `print_tables` to the file.

Similar to `redirect_stdout`, contextlib also has `contextlib.redirect_stderr`, which can be used to redirect the standard error stream.

## Use Cases

Context managers are used when reusable setup or cleanup operations are required before working with certain code snippets. We will explore a couple of common context manager use cases in this section.

### Timer

Context managers can be defined to track the execution time of code. This can be useful in debugging to track the execution time of a group of statements.

The below snippet from *opencv* shows a timer context manager:

```
