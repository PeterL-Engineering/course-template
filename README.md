## Course Template

This repository contains template LaTeX files for homework assignments,
lab reports and course review notes.
Packages, macros and other miscellaneous preamble content is defined
in `commands.tex`.

Large documents such as `review.tex` should be divided into subfiles.

### Organizing large documents

Each section gets its own file, and each section file gets a folder of subfiles with the same name.

```
review.tex                  # root: cover page, TOC, \input of each section
01_section_name.tex         # \section, \input of its subfiles
01_section_name/
├── 1_topic.tex             # \subsection and notes
├── 2_topic.tex
└── floats/                 # figures and tables for this section
02_section_name.tex
02_section_name/
```

Subfiles contain no preamble. Packages and macros go in `commands.tex`.
