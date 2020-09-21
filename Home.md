This page describe in details process of task, needed to release of DocumentServer

## After release: Compile from source code

Currently `Rakefile` neede to run rake task not on `master` branch

Just copy content of https://github.com/ONLYOFFICE/build_tools/blob/develop/Rakefile from develop to master locally

```
git clone https://github.com/ONLYOFFICE/build_tools.git
cd build_tools
git checkout -f master
rake build
```

This process take several hours and should not show any errors in end lines of script
