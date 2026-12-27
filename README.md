# smart-open

Open a file from however it was mentioned in a terminal: a path relative to who knows what, only the tail of a path, with a line number or a dot at the end.

```bash
smart-open src/app.py:42         # goes to the line in Sublime Text
smart-open helpers.py            # found anywhere in the project
smart-open ~/reports/may.html    # html, folders, pdf, sound and video open in their default app
smart-open https://example.com   # and so do links
```

If several files match or none do, you get a notification and the path is copied to the clipboard.


## Installation

Linux only. Needs Python 3, [ripgrep](https://github.com/BurntSushi/ripgrep), `file` and Sublime Text with its `subl` command. Notifications use `notify-send`, the clipboard `xclip` or `xsel`.

```bash
git clone https://github.com/Suor/smart-open.git
ln -s "$PWD/smart-open/smart-open" ~/.local/bin/
```


## How it looks for a file

First match wins:

1. The path as is.
2. The path relative to the current folder, any of its parents, `bases` from the config or any of the folders below.
3. A file whose path ends this way, looked up in turn in:
    - the current git repo,
    - all the folders of your Sublime project, the one that includes the current folder,
    - `additionalDirectories` of Claude Code settings.

Sublime projects are looked for in the current folder, its parents and `sublime_projects` from the config. Folders excluded in a project are skipped.

The current folder is the one passed with `--from <dir>`, the one of a focused [herdr](https://herdr.dev) pane or simply the cwd. Use `--find` to print matches instead of opening them.


## Config

Goes to `~/.config/smart-open.json`, everything is optional:

```json
{
    "bases": ["~/projects"],
    "sublime_projects": "~/projects/.sublime",
    "peers": {"laptop": "desktop", "desktop": "laptop"}
}
```

- `bases` - folders paths may be relative to.
- `sublime_projects` - where you keep `.sublime-project` files, if not in the projects themselves.
- `peers` - ssh alias of the other machine by hostname of this one. Paths not found here, i.e. printed over ssh, are looked up there.

A file found on the other machine only is copied to `~/.cache/smart-open` and opened from there. This needs ssh to work without a password and smart-open to be installed at the same path on both.


## Ctrl+click in Guake

Set the quick open command in Guake preferences to `smart-open %(file_path)s:%(line_number)s`, then:

```bash
smart-open --patch-guake  # asks for sudo, keeps a backup
```

Without the patch Guake only passes on paths it can find itself and opens the rest as links in a browser. Restart Guake afterwards. Run it again once Guake or smart-open is updated.
