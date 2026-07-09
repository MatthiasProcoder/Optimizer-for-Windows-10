# Optimizer-for-Windows-10-
Check Readme 


An optimizer for windows 10 on 8gb ram if your ram is maxing out so is mine so i made one script for it which kills all the not needed apps but needed like antivirus and windows main proccess will still be running here is the script run it in your command prompt with admin and then just have your free ram script is in readme kindly check it now dont git clone this or wont work kindly copy the cmds and then paste it in your laptop/pc

# Commands

powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61 >nul 2>&1 & powercfg -setactive e9a42b02-d5df-448d-aa00-03f14749eb61 >nul 2>&1 & sc config "SysMain" start= disabled >nul 2>&1 & net stop "SysMain" >nul 2>&1 & sc config "WSearch" start= disabled >nul 2>&1 & net stop "WSearch" >nul 2>&1 & sc config "DiagTrack" start= disabled >nul 2>&1 & net stop "DiagTrack" >nul 2>&1 & sc config "ClickToRunSvc" start= demand >nul 2>&1 & reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects" /v VisualFXSetting /t REG_DWORD /d 2 /f >nul & reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" /v EnableTransparency /t REG_DWORD /d 0 /f >nul & reg add "HKCU\Control Panel\Desktop\WindowMetrics" /v MinAnimate /t REG_SZ /d 0 /f >nul & reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v TaskbarAnimations /t REG_DWORD /d 0 /f >nul & reg add "HKCU\SOFTWARE\Microsoft\GameBar" /v AutoGameModeEnabled /t REG_DWORD /d 0 /f >nul & reg add "HKCU\SOFTWARE\Microsoft\GameBar" /v ShowStartupPanel /t REG_DWORD /d 0 /f >nul & reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications" /v GlobalUserDisabled /t REG_DWORD /d 1 /f >nul & wmic pagefileset where name="C:\\pagefile.sys" set InitialSize=4096,MaximumSize=8192 >nul 2>&1 & del /q /f /s %TEMP%\*.* >nul 2>&1 & del /q /f /s C:\Windows\Temp\*.* >nul 2>&1 & echo DONE - restart your PC now for full effect


# second cmd

mkdir C:\Scripts 2>nul & (echo @echo off & echo timeout /t 30 /nobreak & echo powershell -Command "Get-CimInstance Win32_Process ^| Where-Object {$_.ExecutablePath -and $_.ExecutablePath -notmatch '^^C:\\Windows' -and $_.Name -notmatch 'DiscordPTB^|DiscordCanary^|Spotify^|MsMpEng^|SecurityHealth^|avast^|avg^|mcafee^|bitdefender^|eset^|norton^|malwarebytes^|cmd^|powershell^|conhost^|taskmgr^|explorer^|WindowsTerminal'} ^| ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }") > C:\Scripts\clean_startup.bat & schtasks /create /tn "CleanStartupApps" /tr "C:\Scripts\clean_startup.bat" /sc onlogon /rl highest /f

# Uses / who it's for

Low-RAM systems (8GB and under) that need every bit of headroom
Older or budget laptops (like i3-class CPUs) where background overhead has a bigger relative impact
Users who want a quick "debloat" pass after a fresh Windows install
Anyone repeatedly reinstalling Windows (gamers, testers, devs) who wants a fast one-paste setup instead of manually clicking through 10 settings menus
