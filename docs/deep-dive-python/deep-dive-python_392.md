# 这里是重要的部分（实际的服务调用！）
response = simulate_call(service_name, op_name)
responses.setdefault(service_name, {})[op_name] = response
is_implemented = str(not map_to_notimplemented(response))
full_w.writerow(response | {"is_implemented": is_implemented})
