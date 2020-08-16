It’ possible to set HTTP and HTTPS ports and the path of the SSL/TSL certificate files in the `app-config.json`. The file is situated in the `config` folder at the project root.

The schema of the JSON file is:
```
{
    "port"      :
    {
        "http"      : 8084,
        "https"     : 8085
    },
    "path"      :
    {
        "key"       : "",
        "cert"      : ""
    },
    "max_age"   : 31536000
}
```

At default, the HTTP port value is 8084 and 8085 for HTTPS. You can change them with any available port.

If the intention is to use LoIDE in HTTPS you need a valid SSL/TSL certificate. Once you have the certificate you have to put the files `cert` and `key` to the project folder and set their path on the appropriate “key” and “cert” parameters, in the app-config.json
