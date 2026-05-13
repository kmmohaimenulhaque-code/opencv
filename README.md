# opencv
opencv terminal commands
mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~$ cd ~/coding/project1
source venv/bin/activate
bash: cd: /home/mha/coding/project1: No such file or directory
bash: venv/bin/activate: No such file or directory
mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~$ mkdir ~/opencv_project
mkdir: /home/mha/opencv_project: File exists
mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~$ cd ~/opencv_project
mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ python3 -m venv venv
mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ source venv/bin/activate
(venv) mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ pip install opencv-python
Requirement already satisfied: opencv-python in ./venv/lib/python3.14/site-packages (4.13.0.92)
Requirement already satisfied: numpy>=2 in ./venv/lib/python3.14/site-packages (from opencv-python) (2.4.4)
(venv) mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ pip install numpy
Requirement already satisfied: numpy in ./venv/lib/python3.14/site-packages (2.4.4)
(venv) mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ nano webcam.py
(venv) mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ python webcam.py
Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway.
QFontDatabase: Cannot find font directory /home/mha/opencv_project/venv/lib/python3.14/site-packages/cv2/qt/fonts.
Note that Qt no longer ships fonts. Deploy some (from https://dejavu-fonts.github.io/ for example) or switch to fontconfig.
QFontDatabase: Cannot find font directory /home/mha/opencv_project/venv/lib/python3.14/site-packages/cv2/qt/fonts.
Note that Qt no longer ships fonts. Deploy some (from https://dejavu-fonts.github.io/ for example) or switch to fontconfig.
QFontDatabase: Cannot find font directory /home/mha/opencv_project/venv/lib/python3.14/site-packages/cv2/qt/fonts.
Note that Qt no longer ships fonts. Deploy some (from https://dejavu-fonts.github.io/ for example) or switch to fontconfig.
QFontDatabase: Cannot find font directory /home/mha/opencv_project/venv/lib/python3.14/site-packages/cv2/qt/fonts.
Note that Qt no longer ships fonts. Deploy some (from https://dejavu-fonts.github.io/ for example) or switch to fontconfig.
QFontDatabase: Cannot find font directory /home/mha/opencv_project/venv/lib/python3.14/site-packages/cv2/qt/fonts.
Note that Qt no longer ships fonts. Deploy some (from https://dejavu-fonts.github.io/ for example) or switch to fontconfig.
(venv) mha@mha-VivoBook-ASUSLaptop-E510MAB-E510MA:~/opencv_project$ 
