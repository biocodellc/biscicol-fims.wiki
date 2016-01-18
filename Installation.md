**Introduction**

This content is for people wishing to install Biscicol Biocode-FIMS project on their own server.

**Details**

Biocode-FIMS consists of a core set of Java classes and REST services. Those wishing to install their own instance requires purchase of an [http://ezid.cdlib.org/ EZID account].

To run an instance of Biocode-FIMS you will need the following components:

*Requirements:*
  * A unix-based server
  * A java servlet container e.g. Tomcat, Glassfish, Jetty
  * mysql database
  * [Apache Fuseki](http://jena.apache.org/documentation/serving_data/)
  * Get an EZID account and password and reference your NAAN in the configuration properties file.   See http://nt2.net/ezid for more information

*Recommendations:*
  * It is strongly recommended to install BCID on port 80 of your server or, at least use port-forwarding (e.g. from iptables from 80 to whatever port your servlet container runs on).

**Installation and Build**

  * Source code is available on this site
  * Building is done via an Ant build file (provided as part of the distribution)
  * a properties file needs to be configured by copying biscicol-fims.template to bisciciol-fims.props (in the root directory of the distribution) 

**Additional Installation Instructions**
      * Note that references to URLs should begin with "www" as in www.biscicol.org instead of biscicol.org since some browsers (e.g. Firefox) automatically add the "www" and this changes the session designation and creates problems during logging in.

**Notes**
  * It is recommended ALL service calls in the properties file begin with a "www" in the hostname.  