# ANELLO SiPhOG Tools

Use the SiPhOG Loader to update application firmware on ANELLO SiPhOG units with the new MCU.

1. Open the [latest SiPhOG Loader release](https://github.com/Anello-Photonics/ANELLO_SiPhOG_Tools/releases/latest) and download the build for your computer from **Assets**.
2. Obtain the application firmware (`.hex`) for your unit from your ANELLO support contact.
3. Download the [SiPhOG Firmware Update Guide (Word)](./docs/SiPhOG_Bootloader_User_Guide.docx?raw=true) and follow its update instructions. The guide also covers recovery after an interrupted update.

| Computer | Download |
| --- | --- |
| Windows x64 | `siphog-loader-windows-x64.exe` |
| macOS Apple silicon | `siphog-loader-macos-arm64.tar.gz` |
| macOS Intel | `siphog-loader-macos-x64.tar.gz` |
| Linux ARM64 | `siphog-loader-linux-arm64.tar.gz` |
| Linux x64 | `siphog-loader-linux-x64.tar.gz` |

On macOS and Linux, extract the archive before running the loader. Use `SHA256SUMS` in the release assets to verify your download.
