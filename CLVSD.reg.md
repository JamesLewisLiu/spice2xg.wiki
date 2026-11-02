Save below content as a txt, rename it to CLVSD.reg.Then import it to system registry by double-clicking it.
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Cyberlink\Common\CLVSD]
"EnableVMR"=dword:00000001
"EnableVMR9"=dword:00000001
"PreferYV12"=dword:00000001
"EnableDXVA"=dword:00000000
"UIUseHVA"=dword:00000000
"TwinviewDXVA"=dword:00000000

[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Cyberlink\Common\CLVSD]
"EnableVMR"=dword:00000001
"EnableVMR9"=dword:00000001
"PreferYV12"=dword:00000001
"EnableDXVA"=dword:00000000
"UIUseHVA"=dword:00000000
"TwinviewDXVA"=dword:00000000

```