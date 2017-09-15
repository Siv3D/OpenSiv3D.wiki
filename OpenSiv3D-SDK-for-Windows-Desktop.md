| Name           | Date       | Requirements                  |
|:---------------|:-----------|:------------------------------|
| <a href="http://siv3d.jp/downloads/Siv3D/OpenSiv3D(0.1.7)Installer.exe">**OpenSiv3D v0.1.7 Installer**</a> | 15 September 2017 | 🔹 Windows 7 SP1 / 8.1 / 10<br>🔹 Microsoft Visual C++ 2017 15.3<br>🔹 <a href="https://raw.githubusercontent.com/Siv3D/OpenSiv3D/master/doc/vs2017installer.png">Windows 10 SDK (10.0.15063.0)</a> |

## 1. Installing OpenSiv3D SDK
- Run **OpenSiv3D Installer**.
  - Use the Control Panel to uninstall OpenSiv3D SDK.

## 2. Creating a C++/OpenSiv3D Project
1. Lanuch Visual Studio 2017 and create a project by pointing to **New** on the **File** menu, and then clicking **Project**.
2. Click **Visual C++** project types pane and then click **OpenSiv3D(x.x.x)**.  
<img src="https://github.com/Siv3D/File/blob/master/doc/download/project.png?raw=true" width="600" height="367">

> :warning: If no OpenSiv3D project is shown on the list. Project templates should be re-scanned. Open command line and move to _Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE_ and run `devenv /InstallVSTemplates` .<br><img src="https://github.com/Siv3D/File/blob/master/doc/download/devenv.png?raw=true">
3. Type a name for the project.
4. Click **OK** to create the project.

## 3. Building a C++/OpenSiv3D Project
1. **Main.cpp** which contains a sample code is added in the **Source Files** folder in **Solution Explorer**.
2. Click **Main.cpp** and then the file is opened in the Visual Studio editor. 
3. On the **Build** menu, click **Build Solution**.
4. On the **Debug** menu, click **Start Debugging**.
