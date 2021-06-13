# Editing Markdown documents in VS Code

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
- Before you proceed, make sure you have the recommended [Prettier][prettier-extension] and [Markdownlint][markdownlint-extension] extensions installed.
  To open the extensions view, go to File menu > preferences > extensions,
  or press cmd+shift+x. There you should examine the installed extensions and recommended extensions sections.
- You should be well prepared now for editing Markdown.

## Editing files

- Now close the extensions view and open the explorer view (cmd+shift+e).
- Browse the folders section and open a markdown file you want to edit which doesn't have any local modifications.
  There shouldn't be any warnings or problem messages.

### Formatting with Prettier

- [Prettier](prettier.io) is a code formatter that supports many languages, including Markdown.
  What makes it special is that it is opinionated. It formats code in a determined way which mostly can't be changed or configured.
  Markdown e.g. allows for different list symbols like star, plus or dash. Prettier puts dashes everywhere.
  This kind of style flavors have no meaning for the parser, they don't make any difference from the language perspective, but are just a matter of taste.
  Prettier keeps these taste changes out of the code and thus the git diff remains clean.
- In this workspace, Prettier is configured to format on save and is used as default formatter for all files.
- Make some changes, e.g.
  - multiple consecutive blank lines
  - add additional space after list symbol
  - use stars as list symbols
- Save the document, and the additional white-space will disappear and lists use the dash symbol.
- You can also use the format command without saving:
  - Command palette -> Format Document
  - VS Code also has default [key bindings][vscode-keybindings] for that command

### Linting with Markdownlint

- Prettier is just a code formatter, thus it only makes changes which don't change the meaning.
  Markdownlint is a linter for Markdown. Linters often do formatting stuff, but at the first place, they should find issues where a change would alter the meaning:
  - sources of ambiguity, mal-formed coding patterns
  - semantic issues, accessibility bugs
  - inconsistencies
- You should still have opened the Markdown document
- Make some lintable changes:
  - Inconsistency: Skip a heading level, e.g., put a h3 after a h1
  - Accessibility: Create an image without alt text: `![](image.jpg)`
  - Accessibility: Use emphasis instead of a heading: `**Introduction**`
  - Ambiguity: Create a bare URL, simply put `http://example.com` somewhere in the document
  - malformed/mistake: Create a reversed link which is a syntax error: `(malformed link)[malformed.example.com]`
- One or more warnings from markdownlint should appear.
- Click the warning or open the problems view (View menu > Problems or cmd+shift+m).
- The problems view will inform you about the introduced issues
- If you move along the table, the document cursor follows the currently focused problem.
- You probably get several autofix options hitting “show fixes” for the warning shown in the table:
  - Fix this violation of MD011/no-reversed-links
  - Fix all supported markdownlint violations in this document
  - “More information about MD011/no-reversed-links” will open the markdownlint docs in your browser
    where you can read more about the rule that triggered the problem.
- Sometimes there are no autofix options and a violation must be fixed manually.
- Make your changes and if a problem occurs, fix itmanually or via autofix option.

## Conclusion

- You can open a project in VS Code
- You can format and lint a document
- Probably you are now ready to contribute.

[prettier-extension]: https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode
[markdownlint-extension]: https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint
[vscode]: http://code.visualstudio.com
[vscode-download]: https://code.visualstudio.com/Download
[vscode-keybindings]: https://code.visualstudio.com/docs/getstarted/keybindings#_keyboard-shortcuts-reference
[vscode-setup]: https://code.visualstudio.com/docs/setup/setup-overview
[vscode-vc]: https://code.visualstudio.com/Docs/editor/versioncontrol
