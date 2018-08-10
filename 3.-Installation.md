Installation Step. You can skip any step that you already had.

1. Start your Ubuntu OS and open terminal. You also can ssh to your Ubuntu OS box.
2. Install Java 8. Below command is to add java repo to apt and start installation

   `sudo add-apt-repository ppa:webupd8team/java`

   `sudo apt-get update`

   `sudo apt-get install oracle-java8-installer`

   `java -version` make sure it point to java 8 version

3. Install apache2 and mod_jk library

   `sudo apt-get install apache2`

   `sudo apt-get install libapache2-mod-jk`

4. Download Apache Tomcat Server. You can download [here](https://tomcat.apache.org/download-80.cgi). For this tutorial im using Apache Tomcat 8.5.3. Extract and make another copy of the extract file. Below is screenshot of my tomcat file, **see the file naming**.

![two tomcat](http://funkyimg.com/i/2Khj9.png)

5. Upload Clustjsp.war into your OS. You can find this in my repo. We will use for cluster test.

