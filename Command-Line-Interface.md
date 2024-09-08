# Command Line Interface

In addition to the graphical interface, the application supports a Command Line Interface (CLI) for advanced users. You can execute various commands directly from the terminal.

## Basic Syntax
To run the application from the command line, use the following format:
```bash
BKSMTool.exe [command] [options]
```
## Available Commands
```bash
BKSMTool.exe extractall --path <file_path> (--output <output_directory>) (--extension <ext>) (--name <naming>) (-- infofilepath <infofile_path>)
BKSMTool.exe version
BKSMTool.exe help
```
## Examples Usage
```bash
BKSMTool.exe extractall --path="C:\path\to\file.bnk"
BKSMTool.exe extractall --path="C:\path\to\file.bnk" --output="C:\output\directory"
BKSMTool.exe extractall --path "C:\path\to\file.bnk" --output "C:\output\directory" --extension ".mp3" --name "ExtractedFilesFromBnk"
BKSMTool.exe extractall --p="C:\path\to\file.bnk" --o="C:\output\directory" --e=".mp3" --n="event" -i="C:\path\to\file.txt"
BKSMTool.exe version
BKSMTool.exe help
```
