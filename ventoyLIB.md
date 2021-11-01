If you want to use the Python Ventoy Interface class to talk to your Ventoy device, just import it in your script:

```python
import ventoyl
```

To set up an object, simple do:

```python
ventoy_dev = ventoyl.ventoyl()
iso_files = ventoy_dev.get_iso_files()
if isinstance(iso_files, list):
    for file in iso_files:
        print(file);
```

The constructor accepts following parameter:

```python
ventoy_dev = ventoyl.ventoyl([String ventoy_device, Boolean debug])
# ventoy_device: If ventoy_device is type None, the constructor runs the method find_ventoy_device()
# debug: Enable debug mode to retrieve more information in output
```

Following methods are available:

| Method | Purpose |
| ------ | ------- |
| `__init__(ventoy_device=None, debug=False)` | Search for a Ventoy device and mounts it, if _ventoy_device_ is not set. |
| `find_ventoy_device()` | Searching for a Ventoy device on the system. Returns False if nothings found, otherwise True. This method also sets the object variable _device_ (full path of the device) and _devicefs_ (the filesystem) |
| `check_ventoy_mount()` | This method checks whether the filesystem is already mounted or not. Returns True/False. |
| `mount_ventoy_device()` | Mounts the specified/found Ventoy device |
| `umount_ventoy_device()` | Umount the Ventoy device, if mounted |
| `is_ventoy_mounted()` | Returns True if the Ventoy device is mounted, False otherwise |
| `get_ventoy_mount_fir()` |  Returns a String of the current mount point, if Ventoy device is mounted |
| `get_iso_files()` | returns a list of found iso images on the device |
| `delete_iso(String isofile_path)` | Deletes the specified iso file. Returns True if the file successfully deleted, otherwise False |
| `install_latest_Ventoy (Bool gui, Bool force)` | This method downloads the latest released Ventoy tarball, extracts it in a temporary directory and starts the shell installer, if _gui_ is False. If you want to reinstall Ventoy, set _force_ to True. |