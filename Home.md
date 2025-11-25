# **Welcome to the SSL-Pinning-Bypass wiki!**

## Option A : Frida Script Templates (SSL Pinning Bypass)
Since "Thick Clients" can be Desktop (Windows) or Mobile (Android), I have provided templates for both.

## Option A: Windows Thick Client (Native C++ / .NET)
Most Windows thick clients use the OS's crypt32.dll for certificate validation. This script hooks CertVerifyCertificateChainPolicy to force a "Success" response, effectively bypassing SSL pinning for apps using the Windows API.

_ Save as: windows_bypass.js Run: frida -p <PID> -l windows_bypass.js_

## Option B: Universal Android (Java/Kotlin)
For modern mobile thick clients, this is the standard "Universal" approach using multiple overriding techniques.

_ Save as: android_bypass.js Run: frida -U -f <package_name> -l android_bypass.js_