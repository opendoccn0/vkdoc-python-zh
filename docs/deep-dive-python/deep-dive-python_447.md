# 文件：serve/benchmarks/utils/benchmarks.py
from abc import ABC, abstractmethod
class Benchmark(ABC):
    def __init__(self, execution_params):
        self.execution_params = execution_params
        self.warm_up_lines = 0
        if is_workflow(self.execution_params["url"]):
            self.execution_params["inference_model_url"] = "wfpredict/benchmark"
    @abstractmethod
    def warm_up():
        raise NotImplementedError
    @abstractmethod
    def run():
        raise NotImplementedError
    ...
```

基准类是一个具有 `warm_up()` 和 `run()` 抽象方法的抽象基类。以下是从库中展示 `LocustBenchmark` 类的代码片段，该类实现了抽象类：

```
class LocustBenchmark(Benchmark):
    def __init__(self, execution_params):
        self.locust_benchmark_file = Path(__file__).parent / "locust_benchmark.py"
        super().__init__(execution_params)
    def warm_up(self):
        locust_cmd = (
            f"locust  -H {self.execution_params['inference_url']} --locustfile {self.locust_benchmark_file} "
            f"--headless --reset-stats -u {self.execution_params['concurrency']} -r {self.execution_params['concurrency']} -i {self.execution_params['requests']//10} "
            f"--input {self.execution_params['tmp_dir']}/benchmark/input --content-type  {self.execution_params['content_type']} "
            f"--model-url {self.execution_params['inference_model_url']} "
        )
        click.secho("\n\nExecuting warm-up ...", fg="green")
        execute(locust_cmd, wait=True)
        self.warm_up_lines = sum(1 for _ in open(self.execution_params["metric_log"]))
    def run(self):
        locust_cmd = (
            f"locust  -H {self.execution_params['inference_url']} --locustfile {self.locust_benchmark_file} "
            f"--headless --reset-stats -u {self.execution_params['concurrency']} -r {self.execution_params['concurrency']} -i {self.execution_params['requests']} "
            f"--input {self.execution_params['tmp_dir']}/benchmark/input --content-type  {self.execution_params['content_type']} "
            f"--model-url {self.execution_params['inference_model_url']} "
            f"--json > {self.execution_params['result_file']}"
        )
        click.secho("\n\nExecuting inference performance tests ...", fg="green")
        execute(locust_cmd, wait=True)
```

在代码中，我们可以看到 `LocustBenchmark` 类定义了 `warm_up()` 和 `run()` 抽象方法。ABC `Benchmark` 作为蓝图来定义具体的基准类。



### 装饰类方法

`@abstractclassmethod` 装饰器之前被用来定义抽象类方法，结合了 `@classmethod` 和 `@abstractmethod` 的功能。然而，自从 Python 3.3 以来，这个装饰器已经被弃用。在现代 Python（3.3 及以后版本）中，推荐的方法是同时使用 `@classmethod` 和 `@abstractmethod` 装饰器。这种组合实现了与已弃用的 `@abstractclassmethod` 装饰器相同的功能。

当我们需要定义一个在类本身上操作而不是在类的实例上操作的抽象方法时，这种组合非常有用。具体的子类必须将此方法实现为类方法。这种用法将确保子类提供自己的类方法实现，保持一致的接口。

以下是从 *causalml* 库中的示例，展示了抽象类方法的定义：

```
