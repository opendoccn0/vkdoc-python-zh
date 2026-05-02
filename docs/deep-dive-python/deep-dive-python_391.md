# 文件：localstack/scripts/capture_notimplemented_responses.py
def run_script(services: list[str], path: None):
"""向所有 API 发送请求"""
print(
f"将结果写入 '{path}implementation_coverage_full.csv' 和 '{path}implementation_coverage_aggregated.csv'..."
)
with (
open(f"{path}implementation_coverage_full.csv", "w") as csvfile,
open(f"{path}implementation_coverage_aggregated.csv", "w") as aggregatefile,
):
full_w = csv.DictWriter(
csvfile,
fieldnames=[
"service",
"operation",
"status_code",
"error_code",
"error_message",
"is_implemented",
],
)
aggregated_w = csv.DictWriter(
aggregatefile,
fieldnames=["service", "implemented_count", "full_count", "percentage"],
)
full_w.writeheader()
aggregated_w.writeheader()
total_count = 0
for service_name in services:
service = service_models.get(service_name)
for op_name in service.operation_names:
if op_name in PHANTOM_OPERATIONS.get(service_name, []):
continue
total_count += 1
time_start = time.perf_counter_ns()
counter = 0
responses = {}
for service_name in services:
c.print(f"\n=====  {service_name} =====")
service = service_models.get(service_name)
for op_name in service.operation_names:
if op_name in PHANTOM_OPERATIONS.get(service_name, []):
continue
counter += 1
c.print(
f"{100 * counter/total_count:3.1f}% | 调用端点 {counter:4.0f}/{total_count}: {service_name}.{op_name}"
)
