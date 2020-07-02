# SOLR

## Installation Java

+ Import the official AdoptOpenJDK GPG key by running the following command:\
`wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -`

+ Import the AdoptOpenJDK DEB repository by running the following command:\
`sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/`

+ Refresh your package list with apt-get-update and then install your chosen AdoptOpenJDK package. For example, to install OpenJDK 8 with the HotSpot VM, run:\
`apt-get install <adoptopenjdk-8-hotspot>`

+ Set adoptopjdk as default java version:\
`sudo update-alternatives --config java`

## Installation SOLR

+ cd /opt/
+ Download solr source code:\
`sudo wget https://www-eu.apache.org/dist/lucene/solr/7.7.2/solr-7.7.2.tgz`
+ extract compressed source code:
`sudo tar xzf solr-7.7.2.tgz solr-7.7.2/bin/install_solr_service.sh --strip-components=2`
+ run install script:\
`sudo bash ./install_solr_service.sh solr-7.7.2.tgz`

### Response

id: ‘solr’: no such user\
Creating new user: solr\
Adding system user 'solr' (UID 123) ...\
Adding new group 'solr' (GID 130) ...\
Adding new user 'solr' (UID 123) with group 'solr' ...\
Creating home directory '/var/solr' ...

Extracting solr-7.7.2.tgz to /opt\
Installing symlink /opt/solr -> /opt/solr-7.7.2 ...\
Installing /etc/init.d/solr script ...\
Installing /etc/default/solr.in.sh
