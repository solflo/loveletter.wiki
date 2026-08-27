makelove has been throwing errors because setuptools deprecated pkg_resources. i should look more into this, but for now you can just downgrade to version 81 and it works (`pip install setuptools==81.0.0`).

i believe it's also no longer creating `makelove.toml` after this. here's a simple basic file i've been using:

```toml
name = "love_letter_engine"
default_targets = ["lovejs"]
build_directory = "makelove-build"

love_files = [
    "::git-ls-tree::",
    "-*/.*",
    "-wordcounter.lua"
]

icon_file = "icon.png"

```

by the way, if you run into further issues with makelove, i found that it really prefers it if you use git... it shouldn’t require it, but honestly i find that doing so is easier than trying to figure out what the issue is. `git init`, `git add .`, `git commit -m 'whatever'` and it’s happy as a clam.