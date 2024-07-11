Every new version of the ML4W Hyprland Starter will bring new features to your installation and will therefore overwrite file in the .config folder and the .bashrc.

In case you started to modify the configuration files of the ML4W Hyprland Starter you probably want to protect them to get overwritten during the update.

The installation of the dotfiles is based on rsync. And rsync offers a way to define an exclude list for the copy procedure.

You can create a file ml4w-exclude.txt in your home directory and list all files and folders that you want to protect to get overwritten. The file could look like that:

`*.config/waybar/modules.json`
`*.config/ml4w/scripts`



