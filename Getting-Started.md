So, you're about to make a copy of this template? Consider using **GitHub's Fork** feature (or via this [**link**](https://github.com/Secret-Order/KU-SKE-SRS-LaTeX/fork)); this allows you to later pull new template changes to your repository at anytime, or do a hard fork, you do you.

# Environment Setup
In order to get started using LaTeX on your machine, you must first download a TeX distribution that supports at least `LaTeX2e`. There are a number of distributions out there, but we can recommend a few:
* [**MikTeX**](https://miktex.org/) - a modern TeX distribution with a package manager for Windows, macOS and Linux. When you are working on a LaTeX document that requires package downloads, it will automatically do it for you. It's good for beginners and it also keeps your installation as minimal as possible.
* [**TeX Live**](https://www.tug.org/texlive/) - the most versatile and feature-packed distribution. It will preinstall everything for you but there are a few packages that are also available only on TeX Live. A go-to choice for TeX developers.
* [**MacTeX**](https://www.tug.org/mactex/) - a TeX distribution based on TeX Live that has additional features for Mac users.

Then you will need an editor, for this case we'd really recommend getting [Visual Studio Code](https://code.visualstudio.com/) along with [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension. You can use other GUI-based editors like [TeXstudio](https://texstudio.org/) but the template is untested on there, and we are not sure if it'd work.

Lastly, you might need to get a `perl` distribution. For macOS and Linux, you can download `perl` from your package manager. For Windows, however to have better compatibility use, [Strawberry Perl](https://strawberryperl.com/) instead.

## Working Collaboratively
We do **NOT** recommend using our template with online TeX editors like **Overleaf**, as we cannot predict how our page styling/typesetting are going to look like up there, or some packages might not work in cloud.

Instead use Visual Studio Code and its **Live Share** function to work collaboratively!

# Document Setup
## First Time Open
Use Git to clone the forked template into your machine.

Then, open Visual Studio Code and **before anything else, go to `File > Open Workspace From File...` then select the `main.code-workspace` file in the root folder of project.** This will allow you to automatically build documents as you save changes, moreover it will create an `out` directory to contain build files instead of putting out files directly with source.

If trying to build a document in the first time failed, **be sure to check if TeX binaries (e.g. latexmk) is in your `PATH` environment variable.**

## Providing Your Information
In the file `document.tex` there should be a section where you can edit variables for your paper.
```latex
%% -----------------------------------
% Edit the variables for the paper here!
\def \srsTitle{Project Title}
\def \srsAuthorOne{Name Surname}
\def \srsAuthorTwo{Name Surname}
\def \srsAuthorThree{Name Surname}
\def \srsAcademicYear{YYYY}

\def \srsAdvisorName{Project Advisor's Name}
\def \srsCoAdvisorName{Project Co-Advisor's Name}
\def \srsHoDName{Head of Department's Name}
%% -----------------------------------
```
Edit the values in the braces to correctly reflect them when building the document. Omit any variables unneeded.

## Editing Contents
Start add your own contents by modifying files within the **`body` directory**,
each file represents each chapter and is ordered the same as original template.

## Previewing & Building
If you open the project workspace in Visual Studio Code, you will automatically run build on file changes.

For other editors or if you're not using a workspace, use `latexmk` binary and customize the build arguments on your own. Also see how to use `latexmk` [here](https://mgeier.github.io/latexmk.html).

## Further Examples
Check out some of the work using this template!
* [KU Eater SRS](https://github.com/KU-Eater/KUEater-SRS)