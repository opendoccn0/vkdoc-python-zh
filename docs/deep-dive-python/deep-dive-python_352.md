# 文件：modules/processing.py
class Processed:
...
def js(self):
obj = {
"prompt": self.all_prompts[0],
"all_prompts": self.all_prompts,
"negative_prompt": self.all_negative_prompts[0],
"all_negative_prompts": self.all_negative_prompts,
"seed": self.seed,
"all_seeds": self.all_seeds,
"subseed": self.subseed,
"all_subseeds": self.all_subseeds,
"subseed_strength": self.subseed_strength,
"width": self.width,
"height": self.height,
"sampler_name": self.sampler_name,
"cfg_scale": self.cfg_scale,
"steps": self.steps,
"batch_size": self.batch_size,
"restore_faces": self.restore_faces,
"face_restoration_model": self.face_restoration_model,
"sd_model_name": self.sd_model_name,
"sd_model_hash": self.sd_model_hash,
"sd_vae_name": self.sd_vae_name,
"sd_vae_hash": self.sd_vae_hash,
"seed_resize_from_w": self.seed_resize_from_w,
"seed_resize_from_h": self.seed_resize_from_h,
"denoising_strength": self.denoising_strength,
"extra_generation_params": self.extra_generation_params,
"index_of_first_image": self.index_of_first_image,
"infotexts": self.infotexts,
"styles": self.styles,
"job_timestamp": self.job_timestamp,
"clip_skip": self.clip_skip,
"is_using_inpainting_conditioning": self.is_using_inpainting_conditioning,
"version": self.version,
}
return json.dumps(obj, default=lambda o: None)
```

当 `json.dumps` 遇到它无法序列化的对象时，它将使用该对象作为参数调用 `default` 函数。在这种情况下，`default` 函数是 `lambda o: None`，这意味着它将为任何不可序列化的对象返回 `None`。



### json.loads()

`json.loads()` 方法将 JSON 格式的字符串反序列化为 Python 对象。

其签名如下：

```
json.loads(s, *, cls=None, object_hook=None, parse_float=None, parse_int=None, parse_constant=None, object_pairs_hook=None)
```

*参数*:

*   `s`: 要反序列化的 JSON 格式的字符串。

*   `cls` *(默认:* `None`*)*: 用于反序列化 JSON 字符串的自定义 JSONDecoder 子类。如果没有提供，则使用默认的 `JSONDecoder`。

*   `object_hook` *(默认:* `None`*)*: 一个函数，它将被调用以处理任何解码的对象字面量（一个 `dict`）。`object_hook` 的返回值将用于代替 `dict`。

*   `parse_float` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 浮点数的字符串。默认情况下，这相当于 `float(num_str)`。

*   `parse_int` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 整数的字符串。默认情况下，这相当于 `int(num_str)`。

*   `parse_constant` *(默认:* `None`*)*: 一个函数，它将被调用以处理每个要解码的 JSON 常量（`-Infinity`、`Infinity`、`NaN`）的字符串。

*   `object_pairs_hook` *(默认:* `None`*)*: 一个函数，它将被调用以处理任何使用有序对列表解码的对象字面量。`object_pairs_hook` 的返回值将用于代替 `dict`。

以下将探讨 `loads()` 的一些使用示例：

*示例 1*: **Posthog**

```
