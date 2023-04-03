### Getting started with the project:
1. Download and install [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) using the Visual Studio Installer.
2. Install component `Desktop development with C++`
![image](https://user-images.githubusercontent.com/18553678/229593489-e6334970-8503-4b0d-9362-b6f5fcf2aa5e.png)
3. Open [`ReGameDLL_CS/msvc/ReGameDLL.sln`](https://github.com/s1lentq/ReGameDLL_CS/blob/2f88574a949e7c2accae048a9140da7a6d04a022/msvc/ReGameDLL.sln) with Visual Studio 
4. Set the following properties for the ReGameDLL project:
Platform Toolset: `v143` (or any available, if newer). Apply these changes to all project configurations (Debug*, Release*).
![image](https://user-images.githubusercontent.com/18553678/229598495-3f9572a5-bcb4-46a3-8811-6f37e01e1357.png)
Or apply the proposed `Review Solution Actions` 
![image](https://user-images.githubusercontent.com/18553678/229599593-5c0d86c7-90e1-41bf-9c55-5e06f8303295.png)

### Set the output directory for `mp.dll` (optional)
Create a new file `regamedll\msvc\PublishPath.txt` with the following contents:
```
C:\Program Files (x86)\Steam\steamapps\common\Half-Life\cstrike\dlls
```
The compiled library `mp.dll` will be located at the specified path when building the project again.

### Building (compiling) a project
Select the ReGameDLL project, click `Build`. Successful compilation will be reported in the output window, indicating the location of the output file `mp.dll`.
![image](https://user-images.githubusercontent.com/18553678/229600652-05ba22ad-310c-4feb-9cec-a51fb340c1dd.png)

### Debugging in Counter-Strike
Set project `Debugging` property like this:

![image](https://user-images.githubusercontent.com/18553678/229606578-52d141c8-a3fd-4ad7-a1ff-a6d9ef5d61ca.png)

and Run `Local Windows Debugger`:
![image](https://user-images.githubusercontent.com/18553678/229607034-225469c0-dfd7-4204-a7d0-18587b18e417.png)

Result:
![image](https://user-images.githubusercontent.com/18553678/229606917-207e2f8d-c1d8-4a10-8c5d-8d40590d72f2.png)


