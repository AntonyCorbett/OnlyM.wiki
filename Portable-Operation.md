OnlyM can be used in a portable way, i.e. it can be installed and run from a USB drive. The procedure involves installing OnlyM on your PC and then transferring some files to a USB drive so it requires some knowlege of Windows file managament. Instructions are given below:

1. Ensure you are using a recent version of OnlyM (see the **Settings** page to check the version). Portable operation is supported from version 1.4.0.19 onwards.
1. Install OnlyM on your PC using the setup file.
1. Take a blank USB drive and create 2 folders in the root of the drive: "OnlyM" and "Media".
1. Copy all files and folders from your PC's OnlyM installation (e.g. "C:\Program Files (x86)\OnlyM") to your USB drive's **OnlyM** folder. Make sure OnlyM isn't running!
1. Create a command file called start.cmd in the root of your USB drive containing the following single line contents (without the quotation marks): "start OnlyM\OnlyM.exe /source=\Media"
1. Place any media you need in the USB drive's **Media** folder.

You can now run OnlyM from the start.cmd file on the USB drive. Your PC doesn't need to have OnlyM installed on it.
