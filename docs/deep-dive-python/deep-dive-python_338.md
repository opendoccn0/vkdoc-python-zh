# 文件：numpy/distutils/ccompiler.py
def CCompiler_compile(self, sources, output_dir=None, macros=None,
include_dirs=None, debug=0, extra_preargs=None,
extra_postargs=None, depends=None):
"""
编译一个或多个源文件。
"""
global _job_semaphore
jobs = get_num_build_jobs()
