# 为侧面板和主窗口创建水平和垂直布局

```python
side_panel_v_box = QVBoxLayout()

side_panel_v_box.setAlignment(Qt.AlignTop)

side_panel_v_box.addWidget(contrast_label)

side_panel_v_box.addWidget(self.contrast_spinbox)

side_panel_v_box.addWidget(brightness_label)

side_panel_v_box.addWidget(self.brightness_spinbox)

side_panel_v_box.addSpacing(15)

side_panel_v_box.addWidget(smoothing_label)

side_panel_v_box.addWidget(self.filter_2D_cb)

side_panel_v_box.addWidget(edges_label)

side_panel_v_box.addWidget(self.canny_cb)

side_panel_v_box.addWidget(self.apply_process_button)

side_panel_v_box.addStretch(1)

side_panel_v_box.addWidget(reset_button)

side_panel_frame = QFrame()

side_panel_frame.setMinimumWidth(200)

side_panel_frame.setFrameStyle(QFrame.WinPanel)

side_panel_frame.setLayout(side_panel_v_box)

main_h_box = QHBoxLayout()

main_h_box.addWidget(self.image_label, 1)

main_h_box.addWidget(side_panel_frame)
```