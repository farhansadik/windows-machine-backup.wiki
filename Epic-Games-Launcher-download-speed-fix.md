> **Engine.ini code fragment:** <br>
> First open **Run** and type in `%localappdata%` and press enter!
> Now head into the folder called **EpicGamesLauncher**, then into **saved**, then **config**, and then **Windows**, and then finally open `Engine.ini`

```
[HTTP] HttpTimeout=10 HttpConnectionTimeout=10 HttpReceiveTimeout=10 HttpSendTimeout=10

[Portal.BuildPatch]
ChunkDownloads=4
ChunkRetries=20
RetryTime=0.5
```