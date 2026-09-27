

```
keytool -genkeypair -v -keystore keystore.jks -alias brickcontroller2 -keyalg RSA -keysize 2048 -validity 36500 -storepass YOUR_PASSWORT -keypass YOUR_PASSWORT -dname "CN=J0EK3R, OU=Dev, O=BrickController2, L=NA, ST=NA, C=DE"
```

```
[Convert]::ToBase64String([IO.File]::ReadAllBytes('keystore.jks')) | Out-File keystore.b64 -NoNewline
```