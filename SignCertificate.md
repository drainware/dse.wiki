Commands:

Signtool sign /v /ac mscvr-cross-sfroot-g2.crt /s my /n "Drainware Systems S.L." /t http://tsa.starfieldtech.com DrainwareFilter.sys

signtool verify /kp /v DrainwareFilter.sys

inf2cat.exe /driver:C:\Drainware\Certs /os:XP_X64,Vista_X64,7_X64,Server2008_X64

Signtool sign /v /ac mscvr-cross-sfroot-g2.crt  /s my /n "Drainware Systems S.L."  /t http://tsa.starfieldtech.com drainwarefilter.cat
