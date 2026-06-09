### [Taskwarrior](https://taskwarrior.org/)

#### Install using Git

If you are a git user, you can install the theme and keep up to date by cloning the repo:

```bash
git clone https://github.com/dracula/taskwarrior.git
```

#### Install manually

Download using the [GitHub `.zip` download](https://github.com/dracula/taskwarrior/archive/main.zip) option and unzip them.

#### Activating theme

1. Install Taskwarrior for your OS/distribution, see the [Taskwarrior Download Page](https://taskwarrior.org/download/).
2. Create a `.taskrc` (or `taskrc`) file. For help on this see the [Configuration Docs](https://taskwarrior.org/docs/configuration/).
3. Place the `dracula.theme` file in a directory you'll remember (preferably the same one as your `.taskrc` file).
4. Add the following line to your `.taskrc` file:

```
include ~/{your-theme-location}/dracula.theme
```

5. Run `task` to verify the theme is applied.
