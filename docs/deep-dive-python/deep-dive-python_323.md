# 文件：cli/httpie/uploads.py
def observe_stdin_for_data_thread(
env: Environment, file: IO, read_event: threading.Event
) -> None:
...
def worker(event: threading.Event) -> None:
if not event.wait(timeout=READ_THRESHOLD):
env.stderr.write(
f"> warning: no stdin data read in {READ_THRESHOLD}s "
f"(perhaps you want to --ignore-stdin)\n"
f"> See: https://httpie.io/docs/cli/best-practices\n"
)
