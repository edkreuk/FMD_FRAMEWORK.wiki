The Variable Library centralizes the management of variables used throughout the FMD Framework. It is integrated with the `PL_LOAD_ALL` process, allowing Variables(parameters) to be passed dynamically during execution.



**Currently supported variables:**
- `key_vault_name`
- `Lakehouse_schema_enabled`

Additional variables will be supported in future releases.

![Variable Library](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_VARIABLE_LIBRARY.png)

#### Parameters 

PL_LOAD_ALL pipeline

Parameters are added for the ConnectionString and Database name for the SQL_FMD_FRAMEWORK. These parameters are necessary for the built-in logging. Parameters are updated according to your environment during execution of the Setup Notebook.