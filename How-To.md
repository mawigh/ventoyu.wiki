## Install new images

```bash
sudo ventoyu install [-o|--os short_name]
```
**ventoyu** parses the config file to generate and return a list of installable versions.
With the option `-o` you can pass the short name of a configured operationg system in the config file.

## Install or update Ventoy

This function downloads the latest Ventoy release on GitHub and opens the installer.
Just type:
```bash
sudo ventoyu [--device DEVICEPATH] config install [--gui]
```
If you do not want to use the graphical installer (`--gui`), specify a device (e.g. **/dev/sda**) with `--device`.

## Add a URL source to the config file

**ventoyu** reads the _url_config.json_ file to install new or update operating systems.
Before you add a new URL, check it with `check-url`:

```bash
sudo ventoyu check-url [--url URL]
```

To add an URL, type:

```bash
sudo ventoyu add-url [--url URL]
```

If you do not add `--url` you will be asked interactively.

## Output the last n-lines of the ventoyl log file

```bash
sudo ventoyu lastlog [-l NLINES]
```