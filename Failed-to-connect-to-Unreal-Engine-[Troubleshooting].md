## Timed out while trying to connect to Unreal Engine.
![image](https://user-images.githubusercontent.com/20663273/192947655-8aa1d4fb-b81d-4033-9203-d5f4fcff5f67.png)

### Troubleshooting steps:

- Make sure the Unreal Engine plugin _"Python Editor Script Plugin"_ is enabled:  
_(You might need to restart the engine after enabling the plugin)_

  [![EnablePlugin](https://user-images.githubusercontent.com/20663273/192950316-5c3a225b-7cb5-44fd-949a-df0a9bf6f043.png)](https://user-images.githubusercontent.com/20663273/192950316-5c3a225b-7cb5-44fd-949a-df0a9bf6f043.png)
    

<br>

- Make sure the Unreal Engine project setting _"Enable Remote Execution?"_ is ticked:  
_(You might need to restart the engine after enabling this setting)_

  [![EnableRemoteExecution](https://user-images.githubusercontent.com/20663273/192951714-401edd8b-4b61-463c-818a-e1f5225081c4.png)](https://user-images.githubusercontent.com/20663273/192951714-401edd8b-4b61-463c-818a-e1f5225081c4.png)

<br>

- Open up the VS Code settings for the _"Unreal Engine Python"_ extension, and make sure the following settings match with the Python project settings in Unreal:  

  - "Multicast Group Endpoint" _(`ue-python.remote.multicastGroupEndpoint`)_
  - "Multicast Bind Address" _(`ue-python.remote.multicastBindAdress`)_

  [![MatchingSettings](https://user-images.githubusercontent.com/20663273/192955315-3bb3c14c-6bc6-4e16-98ff-a044ef42a398.png)](https://user-images.githubusercontent.com/20663273/192955315-3bb3c14c-6bc6-4e16-98ff-a044ef42a398.png)

<br>

- The "Multicast Group Endpoint" port `6766` might be unavailable, try to change it to e.g. `6767` or `6768` _(or any other port number)_. This must be changed both in Unreal Engine & VS Code settings _(see screenshot above)_.

<br>

- In the VS Code settings for the extension, make sure `ue-python.remote.timeout` has a high enough value for Unreal Engine to have the chance to respond. Note that the timeout is in milliseconds _(1000 = 1 second)_. Default value is 3000 _(3 seconds)_ which should be enough.