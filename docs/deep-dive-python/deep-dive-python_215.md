# Optional[X]与 X | None 或 Union[X, None]相同
x: Optional[str] = "something" if some_condition() else None
if x is not None:
