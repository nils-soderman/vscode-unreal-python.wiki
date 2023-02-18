# What does Developer Mode entail?
When Developer Mode is enabled in Unreal Engine:
* Every time the editor is started a python stub file will be automatically generated at _'\<PROJECT\>/Intermediate/PythonStub/unreal.py'_. This stub file can then be used for code-completion in VS Code.
* With Developer mode enabled extra warnings e.g. usage of deprecated functions will be printed to the output log.

# Enable Developer Mode for a single user

If you want to enable Developer Mode only for the current user, go into: **Edit > Editor Preferences > Python** and tick the checkbox for **Developer Mode**.

![EnableDevMode](https://user-images.githubusercontent.com/20663273/194755423-9bb63956-1227-4e20-8210-b039669cfe5d.jpg)


# Enable Developer Mode for all users
If you want to enable Developer Mode for all users, go into: **Edit > Project Settings > Python** and tick the checkbox for **Developer Mode (all users)** located under the **Advanced** dropdown.

![EnableDevModeAllUsers](https://user-images.githubusercontent.com/20663273/194755428-e29797e8-d3b7-4e65-b423-44e0f03caf4c.png)
