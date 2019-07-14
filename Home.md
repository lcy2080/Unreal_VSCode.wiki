Welcome to the Unreal_VSCode wiki!

## Steps (With Unreal Engine source.)

### Setup Visual Studio Code
> Install [Visual Studio Code](https://code.visualstudio.com/Download).<br>
> Recommend this options for install.<br>
> <p align="center"><img width="580" height="475" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCode_Install_Options.png"></p><br>
> after install, install some extensions<br>
> you can find extensions on here.<br>
> <p align="center"><img width="713" height="453" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCode_Extensions_00.png"></p><br>
> basically I recommend this extensions<br>
* [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)<br>
* [C#](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)<br>
* [C++ Intellisense](https://marketplace.visualstudio.com/items?itemName=austin.code-gnu-global)<br>
* [Unreal Engine 4 Snippets](https://marketplace.visualstudio.com/items?itemName=CAPTNCAPS.ue4-snippets)<br>
> This combination is not as powerful as the Visual Studio and Visual Assist combinations, but is useful if you are already familiar with coding in Unreal.<br>

### Setup Unreal
> link : [Unreal Document - Downloading Unreal Engine Source Code](https://docs.unrealengine.com/en-US/GettingStarted/DownloadingUnrealEngine/index.html)<br>
> refer to this link to install unreal engine from source code.

### Make Project and Change code editor to VSCode

> on **{Your UE4 Source Code Folder}\Engine\Binaries\Win64** Folder, you can find **UE4Editor.exe**<br>
> <br>
> execute **UE4Editor.exe**. if it is the first execution **it takes long time on 45%. It's not an error. Don't worry. Just wait until Editor Loaded.**<br>
> <br>
> <p align="center"><img width="1000" height="692" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/Unreal_MakeProject.png"></p>
> Create Project. I made named "VSCodeProject." click the Create Project Button.<br>
> <br>
> <p align="center"><img width="1000" height="494" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCodeProjectFolder_00.png"></p>
> Close the Visual Studio and Run uproject files.<br>
> <br>
> <p align="center"><img width="491" height="252" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCodeProjectFolder_01.png"></p>
> Click 'Yes' on this window.<br>
> <br>
> <p align="center"><img width="491" height="252" src="https://github.com/lcy2080/Unreal_VSCode/blob/master/Images/VSCodeProjectFolder_02.png"></p>
> It takes quite long time too.<br>
> If have some problem to build project via uproject file, build on visual studio.