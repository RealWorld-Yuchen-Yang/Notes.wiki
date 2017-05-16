# Installation (Mac)
* **brew install hadoop**, installs hadoop
* **hadoop version**, verifies installation
# Configuration
* brew installed configure file location: **/usr/local/Cellar/hadoop/X.X.X/libexec/etc/hadoop**
    * **core-site.xml**, common properties
    * **hdfs-site.xml**
    * **mapred-site.xml**
    * **yarn-site.xml**
* customizing config files
    * declare config file location environment variable **HADOOP_CONF_DIR**, then export
    * declare the above four config files
# sbin directory: /usr/local/Cellar/hadoop/2.7.2/sbin
    * start-dfs.sh
    * start-yarn.sh
    * mr-jobhistory-daemon.sh, mr-jobhistory-daemon.sh [start|stop] historyserver
    * stop-dfs.sh
    * stop-yarn.sh

# Useful External Links
* https://dtflaneur.wordpress.com/2015/10/02/installing-hadoop-on-mac-osx-el-capitan/