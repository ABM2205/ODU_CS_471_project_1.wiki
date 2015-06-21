Tasks:
- Set up QT environment

Link to visual studio addin: http://download.qt.io/official_releases/vsaddin/

If you get an error when trying to create a new Qt project:
- Close out of the new project window
- Find the QT5 menu at the top (near File, Edit, etc.) and go to QT5->Qt Options
- Click add and select your msvc2013_64 directory inside ...\Qt\5.4

If you get errors while building project:
- Make sure the platform you have selected to build for is 64 bit
- Right click on the solution and go to 'Change Solution's Qt Version'
- Select msvc2013_64 and hit OK.
- Reload Visual Studio to get rid of intellisense errors (red underlines everywhere)

Something kind of like this? http://puu.sh/ixt3W/957c8a9838.png