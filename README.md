# SPAppstore sample repository

Apps for Volvo Sensus head units (IHU 3.0, 3.1 and 3.2), ready to add to
Homebrew, the app installer that runs on the unit. It is also a template: make
your own repository by copying it.

These apps are examples, and Hello Tile and Hello GL are not reliable. Apps for everyday use are in
[SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo).

## Add it in the car

Homebrew 1.0.0 and later have this repository in the list, switched off: open **Repositories** and tap the switch to its
left. In older versions choose **Add repository** and type:

```
aaayd/SPAppstore-SampleRepo
```

## Apps

| App | Version | IHU | By | Source |
|---|---|---|---|---|
| Hello Tile | 1.0.0 | all | X119 / OpenIHU | [OpenIHU](https://github.com/x119/OpenIHU) (MIT) |
| Hello GL | 1.0.0 | all | X119 / OpenIHU | [OpenIHU](https://github.com/x119/OpenIHU) (MIT) |
| Sensus Capture | SF | 3.0 | sls13n | [sensus-capture](https://github.com/sls13n/sensus-capture) (MIT) |

Hello Tile has been installed through Homebrew on a car; the other two have not.
Hello GL is an experiment that the unit may refuse to start. Each package holds
its licence.

Apps run with full access to the head unit. Install only what you trust.

## What is in here

```
spappstore.json     the list the car reads; repo-tool.py writes it
packages/           one package per app: a zip, or a .vbf
images/             pictures of apps that the list names
repo-tool.py        adds, removes and checks apps (Python 3.9 or later, nothing to install)
docs/               how to make a repository of your own
```

No source code: that belongs in each app's own repository.

The apps show the ways there are: Hello GL has its picture from `images/`, the others from inside their package. Sensus
Capture is the `.vbf` as its author released it, the others are zips. Named pictures and VBFs need Homebrew 0.1.16 or later.

## Make your own

**[Your own repository, step by step](docs/your-own-repository.md)** covers the app package, publishing, adding it in
Homebrew, testing on a branch, updates, and what the error messages mean. In short:

```sh
python repo-tool.py init . --name "My car apps"    # in a new folder with repo-tool.py in it
python repo-tool.py add . path/to/MyApp            # the app folder, a zip or a .vbf
python repo-tool.py check .
git init -b main && git add -A && git commit -m "First app"
git remote add origin https://github.com/yourname/my-car-apps.git && git push -u origin main
```

Then type `yourname/my-car-apps` in Homebrew under **Repositories**, **Add repository**.

**Does your app write logs?** Write them to the place that all apps share, in a folder with your app's name:

```
\HDD3\homebrew\logs\<App>\<program>.log
```

Write nothing private there: any app can read it. [The rules, and a C file that does it for you](https://github.com/aaayd/SPAppstore/blob/main/docs/logging.md). The sample apps here are older
and do not do this yet.

**Will people find your repository?** Yes, by itself: **Discover** in Homebrew lists public GitHub repositories that have a
`spappstore.json` at the top. To keep yours off that page, put `"discoverable": false` at the top of that file.
[How it works](docs/your-own-repository.md#being-found-on-the-discover-page).

**Want your app listed for everyone?** Make a pull request to [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo#add-your-app), the repository that is on
by default in Homebrew.

## Licences

`repo-tool.py` is part of Homebrew, under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0): copy it into your own
repository and change it as you like, for any noncommercial purpose. It puts no conditions on your apps, which stay under
your own terms. The apps here keep the licences of their authors.
