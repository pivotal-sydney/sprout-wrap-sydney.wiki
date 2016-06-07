## Setting a newly imaged computer's hostname

```
COMPUTERNAME=changeme
sudo scutil --set ComputerName  $COMPUTERNAME
sudo scutil --set LocalHostName $COMPUTERNAME
sudo scutil --set HostName      $COMPUTERNAME
```

## Silencing startup chime

```
sudo nvram SystemAudioVolume=%80
```