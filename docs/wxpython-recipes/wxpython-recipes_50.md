# 通用设置
NAME = "wxImageViewer"
APP = [bdist_esky.Executable("image_viewer.py",
gui_only=True,
icon=exeICON,
)]
DATA_FILES = [ 'mondrian.ico' ]
ESKY_OPTIONS = dict( freezer_module     = FREEZER,
freezer_options    = FREEZER_OPTIONS,
enable_appdata_dir = True,
bundle_msvcrt      = True,
)



