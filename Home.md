# Application structure

The application needs this structure to work

* MQQueueManager.jar - Executable
* lib/ - Third party libraries
* config/ - Config files
** config.xml - Queue Config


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
