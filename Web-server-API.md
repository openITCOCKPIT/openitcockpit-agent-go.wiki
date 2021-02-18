# Webserver API
This documentation descrips the API of the in-build web server of the openITCOCKPIT Monitoring Agent.

## GET /
Check results in json format. The result could be `{}` if the checks did not finish correctly or couldn't be serialized.


## GET /config
If config push mode is enabled it will return the following JSON

```json
{
    "configuration": "base64 string of the configuration file",
    "customcheck_configuration": "base64 string of the custom check configuration file or empty string if it does not exist"
}
```

## POST /config

Expects a JSON with the same format of `GET /config`

The base64 will be decoded and written to the current configuration paths.


## GET /autotls

Returns a certificate signing request (CSR) for Auto-TLS. This will generate a new private key if there's none.

```json
{
    "csr": "contents of the CSR in PEM format"
}
```

## POST /autotls

Stores a new ssl certificate and CA certificate for Auto-TLS.

```json
{
    "signed": "",
    "ca": ""
}
```

### Auto-TLS

After Auto-TLS has been established further certificate updates are only possible from the OITC server, because it is then required to use a valid https connection. You can also enable basic auth if you want additional security for the first "handshake".

The `/autotls` endpoints are only available if `try-autossl=True` is enabled in `config.ini`
