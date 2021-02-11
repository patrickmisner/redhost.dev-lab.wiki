# System Info Overlay

BGInfo

Created logon script `overlay.bat` on \\ph-ad01\scripts


`reg add HKU\.DEFAULT\Software\Sysinternals\BGInfo /v EulaAccepted /t REG_DWORD /d 1 /f`

`\\ph-ad01\scripts\systeminfo-overlay\Bginfo64.exe \\ph-ad01\scripts\systeminfo-overlay\template.bgi /TIMER:00 /nolicprompt`