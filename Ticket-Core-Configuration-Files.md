# Ticketcore Configuration Files
This describes the two configuration files that are being used in the ticketcore module. These are loaded into the program through `config_loader.py`. The objects found in these files are merged into one object called `config` in `config_loader.py`.

## `project_config.json`
This file contains project related configurations that does not change regardless which machine it is running. This should be inside the `ticket_core` folder.

1. `load_pickles`: Value should be either `1` or `0` (default). This option allows the python code to get data directly from database or load data from local pickle files.

2. `out`: Contains filenames for output files. Separated into `pickle` and `excel`.

3. `db`, `masterlist`, `adwords`, `utils`: Contains config specific to each module.

Note: The `files` sub object should contain filenames. These are converted into full paths once loaded by `config_loader.py`. Also, once loaded, `files` key will disappear and any key value pairs under `files` can be accessed directly.

Example:

```json
    "db": {
        "past_days": 90,
        "files": {
            "bi_call_path": "sql_calls/bi_call.txt"
        }
    }
```

"`bi_call_path`" can be accessed through   `config['db']['bi_call_path']` and NOT `config['db']['files']['bi_call_path']`.

## `config.json`
This file contains configurations that are machine/os specific. This include locale settings and complete address directories for output files. It also contains configurations that are private and should not be uploaded in the repository such as account keys and passwords. This should be inside the `ticket_core_private` folder.

* `excel_out` & `pickle_out`: Contains full paths of directory where excel and pickle output files are saved.