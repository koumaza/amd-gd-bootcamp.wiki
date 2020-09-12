## Note
If you have 7-Zip-zstd, WDK installed,

you can skip `Step2` and `Step3`

##  Step.1
### Disable Driver Signature Enforcement (DDSE)

Hold down `Shift⇧`, `Power` `>` `Reboot` (From any locate)

After rebooting, `Startup Settings` `>` `Restart`

After second rebooting, Press `F7` key

##  Step.2
### Install 7-Zip-zstd

[`mcmilk`/`7-Zip-zstd`/`releases`](https://github.com/mcmilk/7-Zip-zstd/releases)

Use the installer for your architecture to install

##  Step.3
### Install WDK

[microsoft.com/.../download/windowsinsiderpreviewWDK](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewWDK)

Download **WDK** from here. No SDK required.
And install

##  Step.4
### Download Driver

[`koumaza`/`amd-gd-bootcamp`/`releases`/`latest`](https://github.com/koumaza/amd-gd-bootcamp/releases/latest)

Download the latest driver of your favorite edition from here.

### Preparing Driver

Extract the driver files using 7zip-zstd.

Then run `CreateCat.cmd`

Follow the dialogue message.

#### Enter Path Example: `V:\App\Microsoft\Windows Kits\10\WDK\bin\10.0.20211.0\x86`

## Step.5
### Install Driver

Run `setup.exe`
