# nomaster
MML files of the PC-98 Touhou era without the master transpose command.
## Removing the master transpose command
1. Convert the PMD (`.M`, `.M2`, `.M86`, `.M26`) into MML with [pmd2mml](https://github.com/Blargzargo/pmd2mml).
You may have to compile `pmd2mml` for your system if you are using a Unix-like OS.
To preserve the metadata, you may have to run the program with the SHIFT-JIS locale.
2. In each `.MML` file, find and replace all instances of the master transpose command.
They will either be in the form of `_MX` or `_M-X`, where `X` is a positive integer.
Be careful not to remove anything else.
3. To listen to the result or convert it into a PMD file, choose one of many [MML compilers](https://mml-guide.readthedocs.io/pmd/setup/)
for your system. For Unix-like OS users, you may have to use WINE.
