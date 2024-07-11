Every new version of the ML4W Hyprland Starter will bring new features to your installation and will therefore overwrite files in the .config folder and the .bashrc.

In case you have started to modify the configuration files of the ML4W Hyprland Starter, you probably want to protect them to get overwritten during the update.

The installation to the target directory of the dotfiles is based on rsync. And rsync offers a way to define an exclude list for the copy procedure.

You can create a file ml4w-exclude.txt in your home directory and list all files and folders that you want to protect to get overwritten. The file could look like that:

```
*.config/waybar/modules.json
*.config/ml4w/scripts
```

This list will protect the file modules.json within the ~/.config/waybar folder and the whole folder ~/.config/ml4w/scripts

In this article you will find more information https://linuxize.com/post/how-to-exclude-files-and-directories-with-rsync/

> Please be aware that you maybe miss new features if you protect many files at the same time. The latest ML4W Hyprland Starter package is always available for you in ~/ml4w



