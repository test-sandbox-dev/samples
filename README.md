# test-sandbox.dev Samples

## Service samples
Few examples of service implementation

### .Net
- **/service/dotnet/p12-file** .Net service with \*.p12 (\*.pfx) server certificate
- **/service/dotnet/pem-files** .Net service with server TLS configuration using PEM certificate and key files

Both projects share user secrets id `TestSandbox.Samples`. Certificate passwords are not stored in `appsettings.json`. Configure the password once (applies to both samples):

```sh
dotnet user-secrets set "Kestrel:Certificates:Default:Password" "<certificate-password>" --id TestSandbox.Samples
```

You can also run the same command from either project directory without `--id` (the id comes from the `.csproj`).

To start a sample from the command line:

```sh
dotnet run
```

### Docker

Both samples listen on HTTPS port 8080. Map host port 8080 and ensure `local.test-sandbox.dev` resolves to the container host (see hosts-file section below). The certificate hostname must match that name.

User secrets are not available in containers. Pass the password with an environment variable:

**p12-file:**

```sh
cd service/dotnet/p12-file
docker build -t p12-file .
docker run --rm -p 8080:8080 \
  -e Kestrel__Certificates__Default__Password='<certificate-password>' \
  p12-file
```

**pem-files:**

```sh
cd service/dotnet/pem-files
docker build -t pem-files .
docker run --rm -p 8080:8080 \
  -e Kestrel__Certificates__Default__Password='<certificate-password>' \
  pem-files
```

## Client samples

### Adding local.test-sandbox.dev to Hosts File

Device connecting to server using certificate from test-sandbox.dev needs to define name in hosts file and access service with that name.

To add `local.test-sandbox.dev` to the hosts file on macOS or Linux, use the following command:

```sh
sudo sh -c 'echo "127.0.0.1 local.test-sandbox.dev" >> /etc/hosts'
```

To add `local.test-sandbox.dev` to the hosts file on Windows, use the following command:

```powershell
Add-Content -Path "$env:SystemRoot\System32\drivers\etc\hosts" -Value "127.0.0.1 local.test-sandbox.dev"
```

### Making test request

You can test the API call using the provided `invoke-service.http` definitions or use it as URL example to invoke same through
browser or other tool.


## Converting P12 (PFX) to PEM Files

To convert a P12 (PFX) file to PEM files with a full chain and encrypted private key, you can use the following OpenSSL commands:

1. Extract the private key from the P12 file and encrypt it as PKCS#8 (required by .NET):

```sh
openssl pkcs12 -in cert.p12 -nocerts -nodes -out key.pem
openssl pkcs8 -topk8 -v1 PBE-SHA1-3DES -in key.pem -out keyenc.pem
```

2. Extract the full chain (certificate and intermediate certificates) from the P12 file:

```sh
openssl pkcs12 -in cert.p12 -nokeys -out cert.pem
```

Replace `cert.p12` with the path to your P12 file. The `keyenc.pem` file will contain the encrypted private key, and the `cert.pem` file will contain the full certificate chain.

These PEM files can then be used in the application configuration. Note that .Net requires encrypted PEM key.
