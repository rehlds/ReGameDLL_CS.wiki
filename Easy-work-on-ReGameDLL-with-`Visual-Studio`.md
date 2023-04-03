### Set the output directory for `mp.dll`
Create a new file `regamedll\msvc\PublishPath.txt` with the following contents:
```
C:\Program Files (x86)\Steam\steamapps\common\Half-Life\cstrike\dlls
```
The compiled library `mp.dll` will be located at the specified path when building the project again.
