show specific field. for scripting.

```sh
minamo.exe -cmd=show -config=./configs_dev/local.json -field=build_path
```

```
$ minamo.exe -cmd=show -config=./configs/win32_steamvr_dev.json -field=build_path
C:\Users\haruna\go\src\github.com\5minlab\minamo\UnityProject_Standalone
```

## parameters

* cmd : `show`, required
* config : config file path, required
* field
    * `build_path`
    * `config_path`
    *  `log_file_path`
    * `unity_path`
    * `project_path`