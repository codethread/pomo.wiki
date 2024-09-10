This app is intentionally small, so a complex IDE integration is not planned, however as a quick hack you can access whether a Pomo is running or not, here is an example from my [neovim config](https://github.com/codethread/PersonalConfigs/blob/43df16a1acc1ce58cc431e8c4a9cb7b481ac58fd/.config/nvim/lua/codethread/pomo.lua)

in short, pomo stores a config file at `~/Library/Application Support/com.pomo.dev/pomo` which is JSON, and you can extract `store.status.running` to get a boolean of a currently running timer.

I use this to present annoying popups every time I try to code if the pomo isn't running