# What does Developer Mode entail?
When Developer Mode is enabled in Unreal Engine:
* Every time the editor is started a python stub file will be automatically generated at _'\<PROJECT\>/Intermediate/PythonStub/unreal.py'_.
* Will also enable extra warnings e.g. for deprecated code, that will be printed to the output log.

# Enable Python Developer Mode for a single user

If you want to enable Developer Mode only for the current user, go into: **Edit > Editor Preferences > Python** and tick the checkbox for **Developer Mode**.


# Enable Python Developer Mode for all users
If you want to enable Developer Mode for all users, go into: **Edit > Project Settings > Python** and tick the checkbox for **Developer Mode (all users)** located under the **Advanced** dropdown.