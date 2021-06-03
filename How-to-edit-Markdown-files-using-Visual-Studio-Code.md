[Visual Studio Code][vscode] (VS Code) is a powerful and flexible but lightweight code and text editor.
It can be customized to support a wide range of platforms and ecosystems
in order to strengthen the quality and efficiency of your open source contributions.
In this guide, you will learn how to get started with editing Markdown pages in VS Code.

## Setup

- If you have already completed these steps, you can skip this section.
- [Setup][vscode-setup] VS Code on your machine.
  If you're on Mac OS and have Homebrew installed, `brew install --cask visual-studio-code` does it as well.
- Open VS Code.
- On Windows you will be asked whether it should add itself to the environment path, that's OK.

## Open the project

Here you have two options:

### Local folder

- If you already cloned the project's or your fork's repository on your local machine,
  open the project's root folder in VS Code (File menu > Open).
- If you have a terminal opened at the project root, you can also enter `code .` there instead.

### Fresh clone

- If you didn't clone the project yet,
  you can use VS Code's builtin git support in order to clone the repo. Read the [help page][vscode-vc] for further information.
- Open the Command Palette (View menu > Command Palette or cmd+shift+p).
- Type “clone” and select “Git: Clone”.
- Enter the repository URL into the input prompt and press enter: <https://github.com/tonic-team/Tonic.site>.
- Choose a location where the repo should be cloned on your machine.
- The repo will be cloned and VS Code will provide you to open the cloned repo folder. Hit Open.
- You should have the project opened in VS Code now.

## Projects, settings, and extensions

- Generally, VS Code treats a folder as a “workspace”.
  A workspace can be customized via configuration files in the hidden .vscode subfolder.
  Our project already has that subfolder containing some settings which is versioned in git,
  a similar principle as for .gitignore applies here.
- If this is the first time you open the project, VS Code will ask you to install the recommended extensions for this repository.
  These recommendations are also part of the repo settings. Hit install.
- Before you proceed, make sure you have the Markdownlint and Prettier extensions installed.
  To open the extensions view, go to File menu > preferences > extensions,
  or press cmd+shift+x. There you should examine the recommended extensions section.

## Editing files

- Now close the extensions view and open the explorer view (cmd+shift+e).
- Browse the folders section and open a markdown file you want to edit which doesn't have any local modifications.
  There shouldn't be any warnings or problem messages.
- Make some changes, e.g. multiple consecutive blank lines, mix list symbols etc.
- A warning from markdownlint should appear.
- Click the warning or open the problems view (View menu > Problems or cmd+shift+m).
- The problems view will inform you about the multiple blanks.
- If you move along the table, the document cursor follows the currently focused problem.
- You probably get several autofix options hitting “show fixes” for the warning shown in the table:
  - Fix this violation of MD012/no-multiple-blanks
  - Fix all supported markdownlint violations in this document
  - “More information about MD012/no-multiple-blanks” will open the markdownlint docs in your browser
    where you can read more about the rule that triggered the problem.
- Sometimes there are no autofix options and a violation must be fixed manually.
- Make your changes and if a problem occurs, fix itmanually or via autofix option.
- Probably you are now ready to commit, push, and create a PR.

[vscode]: http://code.visualstudio.com
[vscode-download]: https://code.visualstudio.com/Download
[vscode-setup]: https://code.visualstudio.com/docs/setup/setup-overview
[vscode-vc]: https://code.visualstudio.com/Docs/editor/versioncontrol
