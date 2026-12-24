# Release an update of your app

A car offers an update when the number `ApplicationVersion` in your repository is **higher** than the one it has installed.
Nothing else counts, not even the version text that people see.

## Steps

1. Raise `ApplicationVersion` in the app's `ManifestFile.ini`. It is a whole number:

   ```ini
   ApplicationVersion = 101        ; was 100
   ```

2. Change the version that people see. Put it in `store.json` (`"version": "1.1.0"`), or give it to `add` below as
   `--version 1.1.0`.
3. Add the new package, check it and publish it:

   ```sh
   python repo-tool.py add . path/to/MyApp --version 1.1.0
   python repo-tool.py check .
   git add -A
   git commit -m "MyApp 1.1.0"
   git push
   ```

Do not edit `spappstore.json` by hand: `add` also writes the package's size and checksum, and without the right ones the
car refuses the download.

For a `.vbf` it is the same, with the file in place of the folder. The number is the one in the `ManifestFile.ini` inside it,
not the `sw_version` letters of the VBF.

If your app is in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo#add-your-app), the repository that is on by default, do the same in your fork of it
and make a pull request.

## What people see

| Your repository has | The button under **Apps** |
|---|---|
| the same `ApplicationVersion` as the car | **Installed**, grey |
| a higher one | **Update**, green |
| a lower one | **Installed**, grey |

Homebrew reads the repositories when it is opened, and when the refresh arrow on **Repositories** is tapped. GitHub may serve
the old list for up to 5 minutes after a push. A repository that is switched off offers no updates.

Nothing is installed by itself: people tap **Update** and confirm. The app's `data` folder is kept, and everything in its
`app` folder is replaced, so keep settings in `data`.

## No Update button?

* `add` printed "is not higher than the published one": `ApplicationVersion` was not raised. Raise it and add again.
* The push is less than 5 minutes old: wait, then tap the refresh arrow.
* The repository is switched off, or another branch of it is chosen.
* The app was put on the car by something other than Homebrew: Homebrew leaves it alone.
* The button says **Not supported**: the app's `ihu` list leaves out this car's version.

## Older versions

The version before stays in the list, and people can go back to it (**Installed**, **Versions**).

* `add ... --forget` does not keep it.
* `add ... --older` adds one from before.
* `remove . "My App" --version 1.0.0` takes one out that should not be used any more.
