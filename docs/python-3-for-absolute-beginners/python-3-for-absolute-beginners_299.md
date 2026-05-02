# 对于每一行，去除空白，在冒号处分割，并创建一个字典 return dict([re.split(":\s*", l.strip(), 1) for l in lines ]) def check_report(report):

"""检查房屋报告字典，确保一切安全"""

to_check = ("door_open_front", "door_open_rear",

"motion_in_living_room", "motion_in_kitchen", "motion_in_attic") for check in to_check:



