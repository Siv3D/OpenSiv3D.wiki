| Name           | Date       | Requirements                  |
|:---------------|:-----------|:------------------------------|
| <a href="http://siv3d.jp/downloads/Siv3D/OpenSiv3D(0.0.8)Installer.exe">**OpenSiv3D 0.0.8 Installer**</a> | 29 March 2017 | Windows 7 SP1 / 8.1 / 10<br>Microsoft Visual C++ 2017 |

## 1. Installing OpenSiv3D SDK
- Run **OpenSiv3D Installer**.
  - Use the Control Panel to uninstall OpenSiv3D SDK.

## 2. Creating a C++/OpenSiv3D Project
1. Lanuch Visual Studio 2017 and create a project by pointing to **New** on the **File** menu, and then clicking **Project**.
1. Click **Visual C++** project types pane and then click **OpenSiv3D(x.x.x)**.  
> :warning: If no OpenSiv3D project is shown on the list. Project templates should be re-scanned. Open command line and move to _Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE_ and run `devenv.exe /InstallVSTemplates` .
1. Type a name for the project.
1. Click **OK** to create the project.

## 3. Building a C++/OpenSiv3D Project
1. **Main.cpp** which contains a sample code is added in the **Source Files** folder in **Solution Explorer**.
1. Click **Main.cpp** and then the file is opened in the Visual Studio editor. 
1. On the **Build** menu, click **Build Solution**.
1. On the **Debug** menu, click **Start Debugging**.
