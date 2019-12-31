Here is a description of the major areas of the repo:


```
.
+-- bin
│   +-- data                                     legacy scripts
│   \-- linux
│       \-- install                              scripts for installing on linux
+-- data
│   \-- grammars                                 tracery grammars
+-- Dockerfile                                   for building Docker image
+-- etc
│   \-- Storybro.ipynb                           the colab workbook
+-- LICENSE
+-- poetry.lock                                  our pinned dependency versions
+-- pyproject.toml                               our poetry project file
+-- README.md
+-- storybro                                     main Python package
│   +-- cli
│   │   +-- commands                             modules containing click commands
│   │   │   +-- models
│   +-- data                                     non-code data files
│   +-- generation                               code related to token inference
│   +-- models.py                                local model management
│   +-- play                                     code related to interactive play
│   +-- registry.py                              remote model management
│   \-- story                                    code related to running a story
```