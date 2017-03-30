You might have a very large development group or you might take contributions from the community. It's probably a good idea to protect connection string and credentials to access resources like Storage, Databases, and Messaging Systems. 

The first step is to create a certificate
 ```
$cert = New-SelfSignedCertificate -CertStoreLocation Cert:\CurrentUser\My -Type DocumentEncryptionCert -KeyUsage DataEncipherment -Subject 'encryption' -Provider 'Microsoft Enhanced Cryptographic Provider v1.0' -NotAfter(Get-Date).AddYears(30)
$securePassword = ConvertTo-SecureString -String "1234" -Force –AsPlainText
$cert | Export-PfxCertificate -FilePath 'private.pfx' -Password $securePassword
$cert | Export-Certificate -FilePath 'public.cer'
```

Then, you want to update the tool to use your certificate. Edit file EncryptionToolOutput/appsettings.json. If you set store Location and certThumbprint it will use the certificate from the Store, otherwise it will use the files public.cer and private.pfx

Add a line in your app.(env).config with the value to encrypt. The attribute "encryptAttr" indicates what attribute needs to be encrypted, in this sample we want to encrypt the "value" attribute.
```
  <appSettings>
    <add key="secret" value="plain text" encryptAttr="value" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" />
  </appSettings>
```

Update "function EncryptTask" and "function DecryptTask" in file "ci.ps1" to make sure it will process the config file you changed. Then run the command
```
.\ci.ps1 -task Encrypt -configuration test-scus -version 0.1
```

Open the config file again, notice the value is encrypted, it removed attribute "encryptAttr", and added attribute "decryptAttr".
```
  <appSettings>
    <add key="secret" value="WR6Hr0r01pUzDlp6dUedVeekitA80WhA3qpdm1r/AJypGNwOgiw8j/Ps8BHeDV5OHDJPlSrpaIH1Fnx1chuh1tc1oL8E1P73+6RceOv7edgVCCc4bZcZpPF78WWcAaTVWRjSHsUEJsSril+/kGUOXmj5YBZKpVidKL++Wi4jrDNLfUygCD/cZBSizdOz69S1PLgbw7VSek8Rea1s/AUt5GEokly+xib/Xnqz2pUJcuuLKN7yf/SDDDwbw+dhtsgq51f6DvR2QKLMkDKOvSxE6blnZlJbAIQ4pSqIUtjb7EcYJOc27Vc8WcisxwlIg9Uvl20lNTZqAPvQdnUuWyD4jg==" xdt:Transform="SetAttributes" xdt:Locator="Match(key)" decryptAttr="value" />
  </appSettings>
```

The config file contains encrypted values so it is safe to commit it in the source code where many developers will read it. Then, only people or Build Machines with access to the private certificate can decrypt and build your project.
```
.\ci.ps1 -task Decrypt -configuration test-scus -version 0.1
.\ci.ps1 -task Build -configuration test-scus -version 0.1
```
