HPE **S**mart **S**torage **A**dministrator **D**iagnostic **U**tility **CLI** reports

Usage
-----
```
Usage: ssaducli [ -adu | -ssd | -val | -logs ] [ command-specific options ]
```
Generate a complete ADU report
------------------------------
It generates a complete report and saves to zipfile
```
# ssaducli -f adu-report.zip
```
you can extract it and view the html file

```
# unzip adu-report.zip

# firefox ADUReport.htm
```
