# 3GPP Rel-16, Rel-17, Rel-18

[Releases](https://github.com/nguyenmanhdung183/3GPP/releases) · [Index](index.csv) · [Checksums](zip-sha256.txt)

While the release assets are pending, download [Tai_3GPP.py](Tai_3GPP.py) and run `python Tai_3GPP.py` with Python 3.9+ and curl to retrieve files from 3GPP. Allow 8 GB free. Rebuilt archives have different timestamps and ZIP hashes. Use sha256.txt for individual files.

Source: https://www.3gpp.org/ftp/Specs/latest/ — 5,149 TS and TR packages. All rights remain with their respective owners.

Rel-16 and Rel-17 are separate ZIP files. Download both Rel-18 parts to the same folder, then open 3GPP_Rel18.zip.001 with 7-Zip or reassemble them before extracting.

Windows Command Prompt

```cmd
copy /b 3GPP_Rel18.zip.001+3GPP_Rel18.zip.002 3GPP_Rel18.zip
```

Linux / macOS

```sh
cat 3GPP_Rel18.zip.001 3GPP_Rel18.zip.002 > 3GPP_Rel18.zip
shasum -a 256 -c zip-sha256.txt
```
