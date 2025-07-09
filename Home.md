This page describe in details process of task, needed to release of DocumentServer.

## Check web documentbuilder

Using [this](https://github.com/ONLYOFFICE/doc-builder-testing) project run `rake` task `rake run_tests_on_web`  
**Make sure [this](https://github.com/ONLYOFFICE/doc-builder-testing/blob/1fe683decc0ebc06ba10324d39e32e6da7bec449/lib/doc_builder_testing/web_doc_builder_wrapper.rb#L15) line has correct server, change it if server is another (f.e. kim.teamlab.info)**

## Rebranding in Docs

Actually this is check of customization options of DocumentServer

This task decribed [here](https://github.com/ONLYOFFICE/testing-documentserver#how-to-run-customization-test)

## After release: Compile from source code

```
git clone https://github.com/ONLYOFFICE/build_tools.git
cd build_tools
git checkout -f master
rake build
```

This process take several hours and should not show any errors in end lines of script

After that call `rake archive` task to create archive with all compiled programs

This archive should be uploaded to `s3` via browser by this [link](https://s3.console.aws.amazon.com/s3/buckets/document-editors-compiled-used-build-tools/?region=us-west-2&tab=overview) (Require login to our corporate account)

After upload started I usually just check DesktopEditors, since it's pretty easy task to run it via
```
cd out/linux_64/onlyoffice/desktopeditors/
LD_LIBRARY_PATH=./ ./DesktopEditors
```
And check that all three document can be created

## After release: check rpm version in repo

Run fresh new **Centos Stream** (9) or **RHEL** (8 or 9) without installed DocumentServer. Can be from DigitalOcean or can be VirtualBox image with snapshot done before installing DocumentServer.


Run instalation scripts to check all distributions:  
* Enterprise Edition
```
#!/bin/bash
sudo dnf -y clean all
sudo dnf -y update
sudo dnf install wget -y
wget https://download.onlyoffice.com/docs/docs-enterprise-install.sh
printf "n\n" | sudo bash docs-enterprise-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo rpm -qa | grep onlyoffice-documentserver
```
* Developer Edition
```
#!/bin/bash
sudo dnf -y clean all
sudo dnf -y update
sudo dnf install wget -y
wget https://download.onlyoffice.com/docs/docs-developer-install.sh
printf "n\n" | sudo bash docs-developer-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo rpm -qa | grep onlyoffice-documentserver
```
* Community Edition
```
#!/bin/bash
sudo dnf -y clean all
sudo dnf -y update
sudo dnf install wget -y
wget https://download.onlyoffice.com/docs/docs-install.sh
printf "n\n" | sudo bash docs-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo rpm -qa | grep onlyoffice-documentserver
```

Next, after script finished installation 
1. Check that version is correct: `sudo rpm -qa | grep onlyoffice-documentserver`
2. Open in browser localhost and check that all 5 editors are correct

**Deprecated**: [repo install guide](https://github.com/ONLYOFFICE-QA/documentserver-install-from-manual/blob/master/README.md)

## After release: Close all bugs with 'Fixed' status on github.com

Check those bugs via [this search](https://github.com/ONLYOFFICE/DocumentServer/issues?q=is%3Aopen+is%3Aissue+label%3Afixed)

**MAKE SURE THAT BUG IS FIXED ON THIS VERSION**

For example most issues are fixed on next major release, it's pretty rare to fix bug from github in hotfix.

If issue is fixed on this version - close it with 
```
DocumentServer vX.X.X is release. This bug should be fixed
```

## After release: Check deb version in dockers

Use this script
```
docker pull onlyoffice/documentserver-ee
docker run -itd -p 80:80 -e WOPI_ENABLED=true --name ds-ee-release onlyoffice/documentserver-ee
sleep 90
docker exec ds-ee-release bash -c "dpkg -l | grep only"
docker exec ds-ee-release supervisorctl start all
xdg-open http://localhost

docker stop ds-ee-release
docker rm ds-ee-release
docker rmi onlyoffice/documentserver-ee
docker pull onlyoffice/documentserver-de
docker run -itd -p 80:80 -e WOPI_ENABLED=true --name ds-de-release onlyoffice/documentserver-de
sleep 90
docker exec ds-de-release bash -c "dpkg -l | grep only"
docker exec ds-de-release supervisorctl start all
xdg-open http://localhost

docker stop ds-de-release
docker rm ds-de-release
docker rmi onlyoffice/documentserver-de
docker pull onlyoffice/documentserver
docker run -itd -p 80:80 -e WOPI_ENABLED=true --name ds-release onlyoffice/documentserver
sleep 90
docker exec ds-release bash -c "dpkg -l | grep only"
docker exec ds-release supervisorctl start all
xdg-open http://localhost

docker stop ds-release
docker rm ds-release
docker rmi onlyoffice/documentserver
```
Copy paste manually parts until blank space and xdg-open to run each docker container \
After it finished downloading browser should open \
Check that version in browser is correct \
Do this for all 3 package versions on the different OS: \
Debian, Centos, KylinOS, Ubuntu(aarch64)
* In case of KylinOS it is necessary to add several parameters - read more in [the guide](https://helpcenter.onlyoffice.com/installation/docs-community-install-docker-kylinos.aspx). Check editors in FireFox integrated browser and check custom security profile: kylin-seccomp7.json.  
* Also check versions in docher hub \
https://hub.docker.com/r/onlyoffice/documentserver-ee/tags \
https://hub.docker.com/r/onlyoffice/documentserver-de/tags \
https://hub.docker.com/r/onlyoffice/documentserver/tags

## After release: check deb version in repo

Run 3 servers: fresh new **Ubuntu** (22.04 and 24.04), **Debian** 12 without installed DocumentServer. Can be from DigitalOcean or can be VirtualBox image with snapshot done before installing DocumentServer.

Run instalation scripts to check all distributions:  
* Enterprise Edition
```
#!/bin/bash
sudo apt update && sudo apt upgrade -y
wget https://download.onlyoffice.com/docs/docs-enterprise-install.sh
printf "n\n" | sudo bash docs-enterprise-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo dpkg-query -l | grep onlyoffice-documentserver
```
* Developer Edition
```
#!/bin/bash
sudo apt update && sudo apt upgrade -y
wget https://download.onlyoffice.com/docs/docs-developer-install.sh
printf "n\n" | sudo bash docs-developer-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo dpkg-query -l | grep onlyoffice-documentserver
```
* Community Edition
```
#!/bin/bash
sudo apt update && sudo apt upgrade -y
wget https://download.onlyoffice.com/docs/docs-install.sh
printf "n\n" | sudo bash docs-install.sh
sudo sed -i 's/"enable": false/"enable": true/' /etc/onlyoffice/documentserver/local.json
sudo systemctl restart ds-converter ds-docservice ds-example
sudo dpkg-query -l | grep onlyoffice-documentserver
```

Next, after script finished installation 
1. Check that version is correct: `dpkg-query -l | grep onlyoffice-documentserver`
2. Open in browser localhost and check that all 5 editors are correct

**Deprecated:** [this](https://github.com/ONLYOFFICE-QA/documentserver-install-from-manual) project.

## After release: check https://sourceforge.net/projects/teamlab/files/ONLYOFFICE_DocumentServer/

Download all 3 platform version of DocumentServer

sourceforge servers sometimes painfully slow, so be patient

Check versions by linux commands:
```
exiftool onlyoffice-documentserver.exe
dpkg -I onlyoffice-documentserver_amd64.deb
rpm -qip onlyoffice-documentserver.x86_64.rpm

```

## After release: check from https://www.onlyoffice.com/download-integration.aspx

There is only windows version is downloading from this page
Check it by 
```
exiftool onlyoffice-documentserver-de.exe
```