# 仅在非静默模式下打印人类建议
def exit_func() -> None:
if quiet:
sys.exit(1)
else:
exit_with_advice(log_path)
