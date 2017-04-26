You might have a very large development group or you might take contributions from the community. It's probably a good idea to protect connection strings and credentials to access resources like Storage, Databases, and Messaging Systems. 

The first step is to create a certificate
 ```
$cert = New-SelfSignedCertificate -CertStoreLocation Cert:\CurrentUser\My -Type DocumentEncryptionCert -KeyUsage DataEncipherment -Subject 'encryption' -Provider 'Microsoft Enhanced Cryptographic Provider v1.0' -NotAfter(Get-Date).AddYears(30)
$securePassword = ConvertTo-SecureString -String "1234" -Force –AsPlainText
$cert | Export-PfxCertificate -FilePath 'private.pfx' -Password $securePassword
$cert | Export-Certificate -FilePath 'public.cer'
```

Update SecureText tool to use your certificate. Edit file packages\SecureText.1.0.0\appsettings.json. If you set store location and thumbprint it will use the certificate from Certificate Store, otherwise it will use the files public.cer and private.pfx

Create a file app.(env).config.securetext with the XPATH values to encrypt. Note: the tool can also encrypt values in JSON documents using JSONPath values. 
```
<secureText>
  <xpath>/configuration/appSettings/add[@key='secret']/@value</xpath>
</secureText>
```

The sample above will encrypt appsetting with key="secret"
```
<?xml version="1.0" encoding="utf-8"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <appSettings>
    <add key="environment" value="Test" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
    <add key="region" value="SouthCentralUS" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
    <add key="secret" value="plain text" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
  </appSettings>
</configuration>
```

Run the command
```
.\ci.ps1 -task Encrypt -configuration test-scus -version 0.1
```

Open the config file again, notice the value is encrypted
```
<?xml version="1.0" encoding="utf-8"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">
  <appSettings>
    <add key="environment" value="Test" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
    <add key="region" value="SouthCentralUS" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
    <add key="secret" value="HuOxBz510J1MrIz7ZYqVOaUqi98sB0VUW91Y2dektkj4Q3z7mIi4/MyBWVbVgEt4H1hZabYz1iAwmUjwkG1ehM8zxaea/mslwFge4bwqvksn9x7ZvrleaTl+Cp12KjOl++ifux+wDsIZCYQ9kmimm+9kpXTAkNKOgnq68xXQYqbWSj4aJ9UFgzJal5DZHY7gUeMYHhjviz0S8FAPGfgSFzW65hcuEraM/XxO22D8E1Au30Lf8E9tuUaL1NZQllTb96hPHMWyl/WXAz7M+CPfKEgCtxK4wwn1YDD+uZaN4g8H4eVRqjhjagyKtYmMTw9UP4go/9C0xNj9lA/Om7N0hw==" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
  </appSettings>
</configuration>
```

The config file contains encrypted values so it is safe to commit. Because SecureText is decoupled from config transformations, rename App.(env).config to (assemblyname).exe.config before commit and running build.

Only people and Build Machines with access to the private certificate can decrypt the file. Running the build task will execute decrypt. Ideally, you want to keep the value encrypted and your application should have the code to decrypt the value in memory before using it. I wrote it this way so it can be used for third party code.
```
.\ci.ps1 -task Build -configuration test-scus -version 0.1

...
Saving changes to C:\ci\test-scus\ConsoleApp1\Package\ConsoleApp1.exe.config
Decrypt completed
```
