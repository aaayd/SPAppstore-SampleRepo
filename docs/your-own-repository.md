# Your own repository, step by step

A repository is a public GitHub repository (or any HTTPS web folder) with a list, `spappstore.json`, and one package
per app: a zip, or the `.vbf` made for installing from USB. There is no sign-up and no approval. You need Python 3.9 or later, git, a GitHub account, and a car with
Homebrew on it.

1. [Make the repository](#1-make-the-repository)
2. [Make the app package](#2-make-the-app-package)
3. [Add the app and check it](#3-add-the-app-and-check-it)
4. [Publish it](#4-publish-it)
5. [Add it in Homebrew](#5-add-it-in-homebrew)
6. [Test on a branch first](#6-test-on-a-branch-first)
7. [Release an update](#7-release-an-update)
8. [When something goes wrong](#8-when-something-goes-wrong)

No app yet? Do steps 1 and 3 to 5 with `packages/0x4F490001-1.0.0.zip` from this repository (Hello Tile), to see
the whole round work before you write anything.

## 1. Make the repository

Make a folder, put [`repo-tool.py`](../repo-tool.py) from this repository into it, and start the list:

```sh
mkdir my-car-apps
cd my-car-apps
# copy repo-tool.py here
python repo-tool.py init . --name "My car apps"
```

The name is what people see in Homebrew. You can change it later at the top of `spappstore.json`. The line `"discoverable"` there says
whether [people can find your repository](#being-found-on-the-discover-page).

## 2. Make the app package

There are two kinds, and Homebrew tells by itself which one it gets:

* **a zip** of the app's folder, as it sits on the unit;
* **a `.vbf`** made for installing the app from USB, as it is. Homebrew takes the app's files out of it. Needs Homebrew 0.1.16 or later.

What must be in it, either way:

| | |
|---|---|
| `ManifestFile.ini` | says what the app is. The `PackageID` must be the app's own. |
| the program | the file that `ViewProcessName` in the manifest names |
| the icons | the files that `IconPath` and `IconPathOTA` in the manifest name, for the car's menu |
| a picture | optional, for Homebrew's own lists: [see below](#the-picture) |
| the rest | whatever the program loads from its folder |

In a zip these files are at its top, not inside another folder:

```
ManifestFile.ini      what the app is: ID, name, version, program, icons
store.json            what the manifest has no place for
MyApp.exe             the program: Windows CE 7, ARM
qml/ ...              whatever else the app needs
app_pane.png  icon.png  mini.png  tile_icon.png
```

Writing the program itself is a subject of its own: see [OpenIHU](https://github.com/x119/OpenIHU) and
[sensus-sdk](https://github.com/sls13n/sensus-sdk).

### ManifestFile.ini

The unit's own format, saved as UTF-16. The easiest way is to take the one from Hello Tile and change it. The lines
that matter here:

| Line | |
|---|---|
| `PackageID` | The app's identity, such as `0x0000009A`. Pick a number no other app uses and never change it. Stay within `0x50` to `0xFF`: every package known to start on a unit has its ID there, and `check` notes others. `0xC1` is Homebrew. |
| `ApplicationName` | The name in the car's menu. It is there once more for each language. |
| `ApplicationVersion` | A whole number. Cars are offered an update only when it is higher than the one they have. |
| `ViewProcessName` | Your program's file name. It must be in the package. |
| `IconPath`, `IconPathOTA` | Icons. They must be in the package. |

### store.json

```json
{
  "version": "1.0.0",
  "summary": "What it does, in one sentence",
  "author": "You",
  "ihu": ["3.0", "3.2"]
}
```

`version` is the text people see; `ApplicationVersion` is the number that cars compare. `ihu` lists the IHU versions
the app is made for. On others it is greyed out. Leave it out if the app runs on all of them.

### The picture

Homebrew shows a picture of each app in its lists. It takes the first of these:

1. the one `spappstore.json` names, such as `"icon": "images/hello-gl.png"`;
2. `icon.png` in the package;
3. `tile_icon.png` in the package;
4. `app_pane.png` in the package;
5. nothing: the app's first letter on a colour.

So a package with an `icon.png` at its top needs nothing more. To give another one, let the tool copy it to `images/`:

```sh
python repo-tool.py add . path/to/MyApp --icon picture.png
```

or put it there yourself and write the `"icon"` line into the app's entry. It must be a PNG of 1 MB at most, best square.
In this repository Hello GL does it that way. In a `.vbf` Homebrew looks up to 4 MB; for larger ones `add` puts the
picture into `images/` for you.

### Making a `.vbf`

Use the one your app is already released as. To check that it holds what is needed, `add` it: that says what is missing.
Only the files it puts into `\HDD3\Qt\0x<PackageID>\app\` count. If you have only the app's folder, a zip is simpler.

## 3. Add the app and check it

Give `add` the app folder, a zip of its contents, or a USB-install `.vbf`:

```sh
python repo-tool.py add . path/to/MyApp
python repo-tool.py check .
```

`add` puts the package into `packages/` and writes its size and checksum into `spappstore.json`. `check` applies the rules
Homebrew applies, and must end with `all good`. Neither runs your app: only a car can tell whether it works.

A VBF is stored as it is (`--zip` makes a zip of it). It has no `store.json`, so say it on the command line:

```sh
python repo-tool.py add . MyApp.vbf --version 1.0.0 --summary "What it does" --author "You" --ihu 3.2
```

`python repo-tool.py --help` lists the rest. Its `test` command needs the Store's own source and is not needed here.

## 4. Publish it

Make an empty **public** repository on GitHub (Homebrew cannot log in), then:

```sh
git init -b main
git add -A
git commit -m "First app"
git remote add origin https://github.com/yourname/my-car-apps.git
git push -u origin main
```

Check what the car will get. This downloads the list and every package from GitHub:

```sh
python repo-tool.py check yourname/my-car-apps
```

## 5. Add it in Homebrew

1. Open **Homebrew** in the car and tap **Repositories**.
2. Tap **Add repository**, type `yourname/my-car-apps`, and tap **Add**. Homebrew reads it at once.
3. Your app is on the **Apps** tab. Tap **Install**, then **Yes**.

What can be typed:

| Address | |
|---|---|
| `yourname/my-car-apps` | the repository on GitHub |
| `yourname/my-car-apps@dev` | its branch `dev` |
| `github.com/yourname/repo/tree/main/car` | a folder in a repository |
| `example.org/apps` | a folder on any web server with HTTPS |

A typing mistake can be corrected with the pencil next to it.

### Being found on the Discover page

On **Repositories**, **Discover** lists public GitHub repositories that others have published, each with an **Add** button. Discover is
in the beta of Homebrew for now (December 2026), and comes to everyone with a later release.

Yours gets on that page by itself, some time after you publish it. You decide with one line at the top of `spappstore.json`:

```json
{
  "format": 1,
  "name": "My car apps",
  "discoverable": true,
  "apps": [ ]
}
```

| `"discoverable"` | On the Discover page |
|---|---|
| `true` | shown |
| no such line | shown |
| `false` | not shown |

* Write `true` or `false` without quotation marks. Anything else than `true` counts as `false`. `python repo-tool.py check .` says which
  one Homebrew takes it for.
* `init` writes the line with `true`. Lists made with an older `repo-tool.py` do not have it, and are shown: add the line yourself
  to change that. It is safe to edit by hand, `add` leaves it as it is.
* The file on the default branch counts, usually `main`. After a push, the change shows within minutes.
* **`false` does not make a repository private.** Anyone who knows its address can still add it, and see it on GitHub.
* A repository without apps is not shown.

People can search that page by the name of the repository, its address and the names of its apps, and tap a repository to see its
apps with their `summary`. So a clear name and a good summary help.

Not on the page? Homebrew uses the search of [gitgrep.com](https://www.gitgrep.com), which does not know every repository and gives at most 30.
Yours can always be added by its address.

### Get your app listed by default

On the Discover page people still have to add your repository themselves. To have your app listed for everyone, make a pull request to
[SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo#add-your-app), the repository that is on by default in Homebrew.

## 6. Test on a branch first

Put what is not ready on a branch of its own. People who added the repository keep seeing `main`.

```sh
git switch -c dev
python repo-tool.py add . path/to/MyApp
git add -A
git commit -m "Try 1.1.0"
git push -u origin dev
```

In the car, open **Repositories**, tap the refresh arrow, then the **Branch** button under your repository, and choose `dev`. The button
is there when a repository has more than one branch, and needs Homebrew 0.1.10 or later. On an older one add
`yourname/my-car-apps@dev`.

When it works, publish it to everyone:

```sh
git switch main
git merge dev
git push
```

Going back to `main` in Homebrew does not put the older version of the app back. For that, open **Installed**, **Versions**,
or remove the app and install it again.

## 7. Release an update

Raise `ApplicationVersion` in `ManifestFile.ini`, then `add`, `check` and push again. Cars that have the app show a green
**Update** button after their next refresh. **[Release an update of your app](updating-an-app.md)** has the steps, and what to
look at when the button does not come.

To take an app out of the list: `python repo-tool.py remove . "My App"`. Cars that have it keep it.

## 8. When something goes wrong

| Homebrew says or does | Why |
|---|---|
| The change does not show up | GitHub serves files up to 5 minutes old. Wait, then tap the refresh arrow on **Repositories**. |
| "The server answered 404 for ..." | The name is mistyped, the repository is private, or `spappstore.json` is not at its top. |
| "There is no app list (spappstore.json) on this branch." | The chosen branch has none. Choose another, or add it there. |
| Your repository is not on the **Discover** page | `"discoverable"` is not `true`, it has no apps yet, or the search does not know it. See [Discover](#being-found-on-the-discover-page). |
| No **Branch** button | There is only one branch, or it was pushed after the last refresh. If the entry says "branches could not be read", tap the pencil and type `yourname/repo@branch`. |
| No update is offered | `ApplicationVersion` was not raised, most often. See [the list](updating-an-app.md#no-update-button). |
| "Your IHU is not supported for this application" | The `ihu` list leaves out this car's version. The "i" at the top of Homebrew shows the version, and has a switch that lets you install it anyway. |
| "An app with this ID is already on the unit ..." | Another app uses your `PackageID`. Pick another number. |
| "The download does not match the checksum ..." | The zip was changed after `add`. Add it again and push both files. If you just did, wait 5 minutes. |
| "This VBF does not install files ..." | It is a firmware VBF, or one that puts nothing into an app folder. |
| A letter instead of a picture | None of the names above is in the package, or the file is not a PNG. Pictures come in after the list, one by one. |
| "The package has no ManifestFile.ini at its top level." | The folder was zipped, not its contents. |
| "Cannot reach ..." | The car has no internet connection at the moment. |

**Logs**, behind the "i" at the top of Homebrew, shows what it did in detail.

## Limits

* A package, and its unpacked files, may be 400 MB each. GitHub refuses files over 100 MB in a repository; put a larger
  zip on a release page and give `add` its address with `--url`.
* Homebrew shows 16 repositories and 256 apps in all.
* Text on the screen is cut at 63 characters for the name, 23 for the version, 199 for the summary and 47 for the author
  (fewer with accented letters).
