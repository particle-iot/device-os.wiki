> This is documentation used by the Particle team to build a new USB driver. Users of Particle products do not need to follow these steps.

Here's an outline of what to do to obtain a signed USB driver:

- obtain a Code Signing certificate from a Trusted Certificate Authority (CA). E.g. Comodo (we have one for the company that expires May 28, 2016 — ask Doc if you need it)
- download and install the Windows SDK and Windows Driver SDK - these are required to obtain the tools `signtool.exe` and `inf2cat.exe`
- create the file run.bat with these contents:

```
inf2cat /v /driver:%~dp0 /os:XP_X86,Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,6_3_ARM
signtool sign /v /f cert.p12 /p p@$$word /tr http://tsa.starfieldtech.com photon.cat spark_core.cat
```

- edit the name of the certificate file `cert.p12` and the password after `/p`. Note that the certificate does not need to be installed to the local machine.

- setup your PATH so that both `inf2cat` and `signtool` are known commands, e.g. 
`set PATH=%PATH%;"c:\program files\windows kits\8.1\bin\x86"`

- in a command prompt, `cd` to the directory containing the drivers to sign and the `run.bat` command

- do run `run`

- The `.cat` files are created and signed. (It's the `.cat` files that provide the signature for the `.inf` files.)

- zip up and deploy!