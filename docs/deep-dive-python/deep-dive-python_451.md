# 文件：ludwig/features/binary_feature.py
class BinaryFeatureMixin(BaseFeatureMixin):
@staticmethod
def type():
return BINARY
@staticmethod
def cast_column(column, backend):
"""将对象类型的列转换为 bool。
当给定对象类型的列时，未经检查的转换为 bool 将所有非空单元格转换为 True。我们直接检查列的值并手动确定要使用的最佳数据类型。
"""
values = backend.df_engine.compute(column.drop_duplicates())
if strings_utils.values_are_pandas_numbers(values):
