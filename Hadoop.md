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

# Format the HDFS before running Hadoop
**hfs namenode -format**

# sbin directory: /usr/local/Cellar/hadoop/2.7.2/sbin
(Note: running the following scripts are before logging into to the HDFS, also include sbin in the environment path is convenient)

    * start-dfs.sh
    * start-yarn.sh
    * mr-jobhistory-daemon.sh, mr-jobhistory-daemon.sh [start|stop] historyserver
    * stop-dfs.sh
    * stop-yarn.sh

# Pseudo Distributed Mode 
* default Web UI
    * namenode: http://localhost:50070/
    * resource manager: http://localhost:8088/
    * history server: http://localhost:19888/

Note: either Web UI or log directory (in Hadoop installation directory **/usr/local/Cellar/hadoop/2.7.2/libexec/logs**) can be used to verify running status

# Useful External Links
* https://dtflaneur.wordpress.com/2015/10/02/installing-hadoop-on-mac-osx-el-capitan/