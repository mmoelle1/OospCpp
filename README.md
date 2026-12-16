# Object-oriented scientific programming with C++

This repository contains the slides and supporting materials for the course *Object-oriented scientific programming with C++*, taught at TU Delft under two course codes: TW3720TW (bachelor’s programme) and WI4771TU (master’s programme).

The lecture materials are available in three formats:

- `notebooks`: JupyterLab notebooks for studying the material before or after each lecture.
- `interactive slides`: slides used during lectures, with the option to modify and run code interactively.
- `static slides`: static versions of the lecture slides.

We strongly recommend using the notebooks and interactive slides in the provided Binder environment. Running them locally requires a properly installed and configured [C++ kernel for Jupyter](https://github.com/jupyter-xeus/xeus-cling). **We do not provide support for setting up or running these materials in a local JupyterLab installation.**

For each week, we also provide:

- `readers`: supplementary reading material for self-study.
- `primers`: Markdown files whose contents you should use as the first prompt in a new conversation with your AI agent. These instructions guide the agent to support the week’s learning goals.
- `prompts`: Markdown files containing the exact prompts used to generate the code examples in the reader.


# Lecture 1 - 11 November 2026

This lecture introduces some of the basic C++ concepts: variables and constants, loops, namespaces and scopes, structuring programs into functions, passing arguments by value and reference, error handling with exceptions, fixed-size arrays and pointers.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 1][badge-binder-lecture]][binder-jupyterlab-lecture1] | [![Lecture 1][badge-binder-lecture]][binder-jupyternb-lecture1] | [![Lecture 1][badge-pages-lecture]][pages-lecture1] | [![Reader 1][badge-reader]][reader1] | [![Primer 1][badge-primer]][primer1] | [![Prompts 1][badge-prompts]][prompts1] |

# Lecture 2 - 18 November 2026

This lecture introduces structures and classes, constructors and destructors, dynamic memory allocation, and two containers from the C++ standard library - `std::array` and `std::vector`.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 2][badge-binder-lecture]][binder-jupyterlab-lecture2] | [![Lecture 2][badge-binder-lecture]][binder-jupyternb-lecture2] | [![Lecture 2][badge-pages-lecture]][pages-lecture2] | [![Reader 2][badge-reader]][reader2] | [![Primer 2][badge-primer]][primer2] | [![Prompts 2][badge-prompts]][prompts2] |

# Lecture 3 - 25 November 2026

This lecture introduces class inheritance, runtime polymorphism, and template meta-programming.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 3][badge-binder-lecture]][binder-jupyterlab-lecture3] | [![Lecture 3][badge-binder-lecture]][binder-jupyternb-lecture3] | [![Lecture 3][badge-pages-lecture]][pages-lecture3] | [![Reader 3][badge-reader]][reader3] | [![Primer 3][badge-primer]][primer3] | [![Prompts 3][badge-prompts]][prompts3] |

# Lecture 4 - 2 December 2026

This lecture introduces concepts and the SFINAE paradigm.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 4][badge-binder-lecture]][binder-jupyterlab-lecture4] | [![Lecture 4][badge-binder-lecture]][binder-jupyternb-lecture4] | [![Lecture 4][badge-pages-lecture]][pages-lecture4] | na | na | na |

# Lecture 5 - 9 December 2026

This lecture introduces concepts and the SFINAE paradigm.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 5][badge-binder-lecture]][binder-jupyterlab-lecture5] | [![Lecture 5][badge-binder-lecture]][binder-jupyternb-lecture5] | [![Lecture 5][badge-pages-lecture]][pages-lecture5] | na | na | na |

# Lecture 6 - 16 December 2026

This lecture introduces enumerators, variadic function templates, tuples, iterators, lambda expressions and algorithms.

| notebook | interactive slides | static slides | reader |primer | prompts |
| :------: | :----------------: | :-----------: | :----: | :----: | :-----: |
| [![Lecture 6][badge-binder-lecture]][binder-jupyterlab-lecture6] | [![Lecture 6][badge-binder-lecture]][binder-jupyternb-lecture6] | [![Lecture 6][badge-pages-lecture]][pages-lecture6] | [![Reader 6][badge-reader]][reader6] | na | na |


[badge-binder-lecture]: https://img.shields.io/badge/interactive-lecture-579ACA.svg?logo=data:image/png;base64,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&style=flat-square

[badge-pages-lecture]: https://img.shields.io/badge/static-lecture-579ACA.svg?style=flat-square
[badge-pdf-lecture]: https://img.shields.io/badge/pdf-lecture-579ACA.svg?style=flat-square
[badge-reader]: https://img.shields.io/badge/pdf-reader-579ACA.svg?style=flat-square
[badge-primer]: https://img.shields.io/badge/md-primer-579ACA.svg?style=flat-square
[badge-prompts]: https://img.shields.io/badge/md-prompts-579ACA.svg?style=flat-square



[binder-jupyterlab-lecture1]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture1.ipynb%26branch%3D2026

[binder-jupyternb-lecture1]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture1.ipynb%26branch%3D2026

[pages-lecture1]: https://mmoelle1.github.io/OospCpp/_static/lecture1.slides.html

[pdf-lecture1]: https://mmoelle1.github.io/OospCpp/_static/lecture1.slides.html?print-pdf

[reader1]: https://mmoelle1.github.io/OospCpp/reader/Reader_week1.pdf

[primer1]: https://mmoelle1.github.io/OospCpp/primers/Primer_week1.md

[prompts1]: https://mmoelle1.github.io/OospCpp/prompts/Prompts_week1.md



[binder-jupyterlab-lecture2]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture2.ipynb%26branch%3D2026

[binder-jupyternb-lecture2]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture2.ipynb%26branch%3D2026

[pages-lecture2]: https://mmoelle1.github.io/OospCpp/_static/lecture2.slides.html

[pdf-lecture2]: https://mmoelle1.github.io/OospCpp/_static/lecture2.slides.html?print-pdf

[reader2]: https://mmoelle1.github.io/OospCpp/reader/Reader_week2.pdf

[primer2]: https://mmoelle1.github.io/OospCpp/primers/Primer_week2.md

[prompts2]: https://mmoelle1.github.io/OospCpp/prompts/Prompts_week2.md



[binder-jupyterlab-lecture3]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture3.ipynb%26branch%3D2026

[binder-jupyternb-lecture3]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture3.ipynb%26branch%3D2026

[pages-lecture3]: https://mmoelle1.github.io/OospCpp/_static/lecture3.slides.html

[pdf-lecture3]: https://mmoelle1.github.io/OospCpp/_static/lecture3.slides.html?print-pdf

[reader3]: https://mmoelle1.github.io/OospCpp/reader/Reader_week3.pdf

[primer3]: https://mmoelle1.github.io/OospCpp/primers/Primer_week3.md

[prompts3]: https://mmoelle1.github.io/OospCpp/prompts/Prompts_week3.md



[binder-jupyterlab-lecture4]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture4.ipynb%26branch%3D2026

[binder-jupyternb-lecture4]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture4.ipynb%26branch%3D2026

[pages-lecture4]: https://mmoelle1.github.io/OospCpp/_static/lecture4.slides.html

[pdf-lecture4]: https://mmoelle1.github.io/OospCpp/_static/lecture4.slides.html?print-pdf



[binder-jupyterlab-lecture5]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture5.ipynb%26branch%3D2026

[binder-jupyternb-lecture5]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture5.ipynb%26branch%3D2026

[pages-lecture5]: https://mmoelle1.github.io/OospCpp/_static/lecture5.slides.html

[pdf-lecture5]: https://mmoelle1.github.io/OospCpp/_static/lecture5.slides.html?print-pdf



[binder-jupyterlab-lecture6]: https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dlab%252Ftree%252FOospCpp%252Fnotebooks%252Flecture6.ipynb%26branch%3D2026

[binder-jupyternb-lecture6]:
https://mybinder.org/v2/gh/mmoelle1/OospCpp/binder?urlpath=git-pull%3Frepo%3Dhttps%253A%252F%252Fgithub.com%252Fmmoelle1%252FOospCpp%26urlpath%3Dtree%252FOospCpp%252Fnotebooks%252Flecture6.ipynb%26branch%3D2026

[pages-lecture6]: https://mmoelle1.github.io/OospCpp/_static/lecture6.slides.html

[pdf-lecture6]: https://mmoelle1.github.io/OospCpp/_static/lecture6.slides.html?print-pdf

[reader6]: https://mmoelle1.github.io/OospCpp/reader/Reader_week6.pdf

&copy; Copyright 2026 by Matthias Möller.
