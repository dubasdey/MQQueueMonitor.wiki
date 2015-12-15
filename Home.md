# Application structure

The application needs this structure to work

* MQQueueManager.jar - Executable
* lib/ - Third party libraries
* config/ - Config files
 * config.xml - Queue Config


# Application config.xml structure 

The configuration file could be created using the visual editor (Beta) or creating an XML file (config.xml) with the content required in the folder (config)

Heres an example. 
<pre>
    &lt;config&gt;
	    &lt;queues&gt;
		     &lt;queue desc="Queue Name"&gt;
			    &lt;host&gt; Host &lt;/host&gt;
			    &lt;port&gt; Port&lt;/port&gt;
			    &lt;channel&gt; Channel &lt;/channel&gt;
			    &lt;manager&gt; Queue Manager &lt;/manager&gt;
			    &lt;name&gt; Queue Name &lt;/name&gt;
			    &lt;poll&gt; poll time in ms&lt;/poll&gt;
		     &lt;/queue&gt;
	     &lt;/queues&gt;
    &lt;/config&gt;
</pre>


# Implementing logger

The application supports logging using java util logging.

To  enable loggging create a file in the folder **./config/** with the name **logging.properties** and logger configuration content compatible to Java Util Logging (JULI)

Example:
<pre>
handlers=java.util.logging.FileHandler
.level=ALL
java.util.logging.SimpleFormatter.format=[%1$tc] %4$s: %5$s%6$s%n
java.util.logging.FileHandler.level=ALL
java.util.logging.FileHandler.pattern=./log/MQqm.log
java.util.logging.FileHandler.limit=50000
java.util.logging.FileHandler.count=1
java.util.logging.FileHandler.formatter=java.util.logging.SimpleFormatter
</pre>
For this example is required to create the folder **log** to store the log file

