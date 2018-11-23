# FAQ.

1. What is the software showing the heart rate behind the program?

_Answer_: The device I used is the Medical Econet Compact 5 ([see it here](https://www.medical-econet.com/en/products/item/compact-5)). It has a software to display the heart rate, Sp02, ... so I can use those for comparison. 

2. How to install pyqt4 in python 3?

_Answer_: Download file wheel PyQt4‑4.11.4‑cp35‑cp35m‑win_amd64.whl from [this site](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyqt4) and use `pip install /your_path/PyQt4‑4.11.4‑cp35‑cp35m‑win_amd64.whl` to install it.

3. How to get bpm plot of the same length of the video?

_Answer_: append bpm and times in a text file every frame. New update has this feature. run `python test_image_processing.py`