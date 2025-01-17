This page documents how to load game file modifications on NFSCO.

>[!IMPORTANT]
If you do not have a NFSCO installation yet, see [NFSCO - Installation Guide](NFSCO-‐-Installation-Guide).

## Steps
1. Prepare your modified game files.
2. Open your NFSCO installation directory.
3. Open the `NFSCO` directory.
4. Open the `files` directory.
5. Create a directory for your modified game files. For this guide, the directory name is `test`.
6. Copy your modified game files and place them in this directory while maintaining the original directory structure. For example, if we are modifying the original `GLOBAL.LZC` file found in the `GLOBAL` directory, the file should be copied to the `test\GLOBAL` directory.
7. Execute `bootstrapper.exe` using the `+mount test` command-line parameter to start NFSCO with your game modification.
