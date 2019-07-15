
> Open **.vscode** folder. you can see **.vscode** folder Explorer window on right side of Visual Studio Code.
> <p align="left"><img width="763" height="507" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCode_Debugging_Setup_00.png"></p>
> You can see 'launch.json', 'tasks.json'.

### Add Build Option

> First, open **tasks.json**.<br>
```json
"tasks": [
  {
    "label": "VSCodeProject Win32 Debug Build",
    "group": "build",
    "command": "Engine\\Build\\BatchFiles\\Build.bat",
    "args": [
      "VSCodeProject",
      "Win32",
      "Debug",
      "F:\\Documents\\Unreal Projects\\VSCodeProject\\VSCodeProject.uproject",
      "-waitmutex"
    ],
    "problemMatcher": "$msCompile",
    "type": "shell",
    "options": {
      "cwd": "G:\\UnrealEngine"
    }
  },
  ...
]
```
> <p align="left"><img width="1000" height="462" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCode_Debugging_Setup_01.png"></p>
> on label, enter something what you want. it just ID.<br>
> next on group, command, problemMatcher, type, options. except args, just copy and paste from other.<br>
> on args, first argument is target name. second is platform name. third is configuration name. fourth argument is uproject file path. fifth argument is not important now. just copy and paste.<br>
> on 'Source' folder, you can see the '{ProjectName}.Target.cs'<br>
> Copy and Paste this file. and change name to '{TargetName you want}.Target.cs' and change class name and class constructor to '{TargetName you want}Target'<br>
> on usual, there are four build target named {ProjectName}, {ProjectName}Editor, {ProjectName}Server, {ProjectName}Client.<br>
> You can add custom build target.<br>
> The following options are added: when my added target name is 'VSCodeProjectCustom'
```json
"tasks": [
...
  {
    "label": "VSCodeProjectCustom Win64 Debug Build",
    "group": "build",
    "command": "Engine\\Build\\BatchFiles\\Build.bat",
    "args": [
      "VSCodeProjectCustom",
      "Win64",
      "Debug",
      "F:\\Documents\\Unreal Projects\\VSCodeProject\\VSCodeProject.uproject",
      "-waitmutex"
    ],
    "problemMatcher": "$msCompile",
    "type": "shell",
    "options": {
      "cwd": "G:\\UnrealEngine"
    }
  },
  ...
]
```
> now on build options (ctrl + shift + B, on Windows), you can see "VSCodeProjectCustom Win64 Debug Build."


### Add Debug Attach Option

> on **launch.json**, You can add debugging options.<br>
> In this part, we will add configuration for 'VSCodeProjectCustom' and make configuration without build.
```json
"configurations": [
  {
    "name": "VSCodeProjectCustom (Debug)",
    "request": "launch",
    "preLaunchTask": "VSCodeProjectCustom Win64 Debug Build",
    "program": "F:\\Documents\\Unreal Projects\\VSCodeProject\\Binaries\\Win64\\VSCodeProjectCustom-Win64-Debug.exe",
    "args": [
      ],
    "cwd": "G:\\UnrealEngine",
    "stopAtEntry": false,
    "externalConsole": true,
    "type": "cppvsdbg",
    "visualizerFile": "G:\\UnrealEngine\\Engine\\Extras\\VisualStudioDebugging\\UE4.natvis"
  },
...
]
```