# Troubleshooting

Here are some common issues and their solutions.

## The application won't start
- Ensure you have installed the required .NET Framework (version 4.8.1 or higher).
- Check that you have installed the Bass Audio Library. (root folder of BKSMTool, Bass.dll/Bassenc.dll/bassenc_mp3.dll/bassenc_ogg.dll)

## Audio files won't play
- Verify that the file format is supported (e.g., `.mp3`, `.wav`, `.ogg`).
- Check the audio output settings and ensure your speakers or headphones are correctly configured.

## File dialogs don't appear
- The custom file dialogs are only supported on Windows Vista and newer. Ensure your OS is compatible.

## Command Line Errors
- Double-check the syntax of your command. You can use the `help` command for assistance:
    ```bash
    BKSMTool.exe help
    BKSMTool.exe extractall --help
    ```

If you continue to experience issues, please [open an issue](https://github.com/your-repo/issues) on GitHub.