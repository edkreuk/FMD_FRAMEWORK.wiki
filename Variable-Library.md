The Variable Library centralizes the management of variables used throughout the FMD Framework. It is integrated with the `PL_LOAD_ALL` process, allowing Variables(parameters) to be passed dynamically during execution.

Variable Library default:

This library is used for default Variables, Variables can be set in the NB_SETUP_FMD notebook. Keyvault settings are for future usage

**Currently supported variables:**
- `key_vault_name`
- `Lakehouse_schema_enabled`

Additional variables will be supported in future releases.

![Variable Library](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_VARIABLE_LIBRARY.png)

Variable Library configuration:

Variables are set during the the deployment of the FMD Framework. The configuration settings van be changed in case you want to have different configuration databases. Needs to be applied manually

**Currently supported variables:**
- `key_vault_name`
- `Lakehouse_schema_enabled`

![Variable Library](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_VARIABLE_LIBRARY_CONFIGURATION.png)