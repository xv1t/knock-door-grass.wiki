# Batch script `request-access.cmd`

```bat
@echo off
rem ##
rem ## version 2020-05-06
rem ##

SetLocal EnableDelayedExpansion
rem SET CONF_NAME=%~n0
SET CONF_NAME=%1

IF "%CONF_NAME%" == "" (
  echo Configuration argument is not set!
  pause
  exit /b
)

SET PORTS_FILE=%USERPROFILE%\%CONF_NAME%_table.txt
SET TARGET_FILE=%USERPROFILE%\%CONF_NAME%_target.txt
SET TARGET_HOST=127.0.0.1
SET /a DIFF=28

IF NOT EXIST %PORTS_FILE% (
  echo Table file "%CONF_NAME%_table.txt" not exists!
  pause;
  exit /b
)

IF NOT EXIST %TARGET_FILE% (
  echo Target file "%CONF_NAME%_target.txt" not exists!
  pause;
  exit /b
)

rem echo %~n0

for /F "tokens=1" %%h in (%TARGET_FILE%) do (
	SET TARGET_HOST=%%h
)

SET TITLE_STR=%~n0: 
title %TITLE_STR%

for /F "tokens=*" %%x in (%PORTS_FILE%) do (
	SET TITLE_STR=!TITLE_STR! ..
	CLS
	echo !TITLE_STR!
	for /F "tokens=1,2,3,4,5" %%a in ("%%x") do (
		SET COMMAND=UNKNOWN
		
		if  "%%a" == "I" (
			set /A size=%%b-%DIFF%			
			ping %TARGET_HOST% -l !size! -n %%c -w 1000 >NUL
			)
			
		rem TCP knock
		if  "%%a" == "T" (
			SET COMMAND=NC.EXE			
			)
		rem UDP knock
		if "%%a" == "U" (
			SET COMMAND=NC.EXE			
		)		
		
		title !TITLE_STR!
		SET SECONDS=%%d

		TIMEOUT /T !SECONDS! /NOBREAK  >NUL
		
		rem echo e: %%e
	)	
)
title %TITLE_STR% Done
echo Done
ping 127.34.123.75 -n 2

EndLocal
```
# Configuratoin name
Run script with one argument, for example, `my-knock-rules-1`
```
request-access my-knock-rules-1
```
`my-knock-rules-1` - is a your configuration name!

Or create desktop shortcat link with in 
```
C:\Windows\System32\cmd.exe /C d:\scripts\request-access.cmd my-knock-rules-1
```

# Option files
## _target.txt
In the home dir, for example `my-knock-rules-1_target.txt`
```
myhost.example.com
```
## _table.txt
Text file for example `my-knock-rules-1_table.txt`
```
I 876 2 1
I 123 1 2
I 765 1 0
```
Columns in ther file
1. I - ICMP
2. Number - ICMP packet size
3. Packet count
4. Pause in the seconds

