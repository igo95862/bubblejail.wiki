If an application is missing a profile but there is a related software with existing profile that profile can be used.

For example, `chromium` profile can be used on any chromium derived browser such as [qutebrowser](https://qutebrowser.org/).

Frist, Install qutebrowser from your distro repositories.

Once qutebrowser has been installed, generate a bubblejail instance using `chromium` profile but disable the desktop entry creation.

```shell
[username@hostname ~] bubblejail create --no-desktop-entry --profile chromium qutebrowser
```

Now a desktop entry can be created from the qutebrowser's desktop entry. 

```shell
[username@hostname ~] bubblejail generate-desktop-entry --desktop-entry /usr/share/applications/org.qutebrowser.qutebrowser.desktop qutebrowser
```

The sandboxed qutebrowser can now be launched with **qutebrowser bubble** desktop entry. 