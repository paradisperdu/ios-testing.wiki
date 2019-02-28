# Cydia Impactor

http://www.cydiaimpactor.com/



- Download .deb
- Connect device to laptop
- Launch impactor
- Select the binary
- Authenticate to get a certificate
- Approve certificate on the device
  - Settings > General > Profile & Device Management 
    - Trust
- Needs internet access for signing 

# Libideviceinstaller

```
ideviceinstaller -i app.ipa
```

# Manual Install

```
scp -r app.app/ root@xxx.xxx.xxx.xxx/Applications/
cd /Applications/app.app/
chmod +x app
uicache
```

# installipa

- Install installipa from BigBoss Repo in Cydia
- Install appsync from Karen's repo in cydia
- Copy the IPA 

```
installipa app.ipa
```

