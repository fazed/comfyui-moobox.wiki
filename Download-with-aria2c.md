# Download faster with aria2c

aria2c is a free download program. MooBox LM can use it for your downloads instead of the built-in downloader.

1. Install aria2c yourself. MooBox never downloads or installs it.
2. In **Settings > Downloads > Queue**, set **Download engine** to `aria2`.
3. If your computer cannot find aria2c by itself, fill in **aria2c executable**: the full path to the program, for example `C:\Toolsria2ria2c.exe`.

If aria2c is missing or does not work, downloads use the built-in downloader, and **Diagnostics** tells you why. The same two settings, `download_backend` and `aria2c_path`, are described in [Settings and environment variables](Settings-and-Environment).
