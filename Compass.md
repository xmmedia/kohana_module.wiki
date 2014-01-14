Some scripts to help using/running compass. The template is now setup to use grunt, so it's uncommon to use these scripts, but good to keep around.

`compass_compile.sh`
```bash
#!/bin/bash
# compiles the SASS files for the project and the libraries (just in case)
cd html/xm/ && compass compile . --time --environment development && cd ../..
compass compile . --time --environment development
```

`compass_watch.sh`
```bash
#!/bin/bash
# watches the current project, including the xm library
compass watch . --time --environment development -I html/xm/css/sass/
```