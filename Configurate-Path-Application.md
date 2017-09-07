 The application that could help to manage plugins and scripts startup paths.
When MotionBuilder starts, it will use selected paths to load plugins and scripts.

![](https://github.com/Neill3d/MoBu/blob/master/Documentation/Images/ConfigApp.jpg)

_NOTE!_ To work properly, the application should be opened with administration rights.

The App works with environment variables 
* MOTIONBUILDER_PLUGIN_PATH
* MOTIONBUILDER_PYTHON_STARTUP

### UI

**Refresh** - button to check current environment variables set and to update list boxes

**Apply** - checked paths will be added to environment variables, so that motionbuilder will load plugins and script on next launch

### Download

 Compiled windows binary you can find in MoBu\bin folder inside the ConfiguratePath.rar

### Source code

 Source code is written in Delphi XE6