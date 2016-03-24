h1. Octopus UPS Library

{{toc}}

h2. Purpose

The Octopus UPS library provides different classes to manage UPS systems. Currently, only the Tripp Lite SU1500RTXL2Ua is supported. New UPS systems may be added, only requirement is that they implement UPS interface. This becomes useful if a program is developed to manage different UPS systems. The program would not worry about specific methods to manage the different UPS because they can use the general UPS interface object to manage it.

h1. Installation

h2. Modifying the package

# Clone the repository.
# Perform the modifications on the source code and document accordingly. Remember to implement the UPS interface if creating a new UPS type.
# Create the class files using the provided scripts (only available for Linux). If the scripts cannot be used, keep same file structure and create the class files in separate @class@ directory.
# Test the modifications by running a test program.
# Create the JAR file (with provided script) and upload to Redmine project, under *Files*.
# Update necessary documentation on Redmine project.
# Be sure to tag this version via git (@git tag -a vx.y -m 'vx.y'@ where x is major version number and y is minor version number).
# Update repository on Redmine (@git push origin master@ and also push tag information @git push --tags@).

h2. Installing as a library

# Copy the JAR files from this project site on Redmine, under *Files*. There should be a total of 4 Java archive files: octopus-ups.jar, octopus-utils.jar, 
# Copy the @javadoc@ directory, in case, program documentation is needed.
# The Java JAR files must be in the classpath of the current program in order for the libraries to be used.
# Test by instantiating a class from the octopus-ups library. If @ClassNotFoundException@ is thrown, then the JAR file is not part of the class path.

h1. Rebuilding the Package

h2. Generating the Java class files

A script is available (for Linux OS) to generate the class files automatically. If running on a Windows OS the following parameters need to be defined when compiling the source files:<pre>
javac -d /path/to/class -cp ... /path/to/src/*.java ...</pre>*NOTE:* The @octopus-utils.jar@ file must exist under the project @jar@ directory otherwise, source will not compile.
The important attribute to note is the @-d@ flag, which defines where the class files will be generated. If developing on a Linux machine, run the script as follows:<pre>
/bin/sh /usr/local/octopus-ups/generate_class</pre>

h2. Generating the Javadoc files

A script is available (for Linux OS) to generate the javadoc files automatically. If running on a Windows OS the following command needs to be executed:<pre>
javadoc -d /javadoc/path/ -sourcepath /src/path octopus.ups</pre>
The @-d@ parameter defines the directory to create the javadoc files. The @-sourcepath@ flag defines the path to the source directory. If developing on a Linux machine, run the script as follows:<pre>
/bin/sh /usr/local/octopus-ups/generate_javadoc</pre>

h2. Generating the JAR files

A script is available (for Linux OS) to generate the JAR files automatically. If running on a Windows OS the following command needs to be executed:<pre>
jar cvf octopus-ups.jar -C /path/to/class/dir octopus/</pre>
The first parameters @cvf@ indicate that a new archive is being created with verbose output and force is enabled. The @-C@ parameter makes the jar utility change into the provided classpath. The last parameter is the root directory of where the class files are stored.
If developing on a Linux machine, run the script as follows:<pre>
/bin/sh /usr/local/octopus-ups/generate_javadoc</pre>

h1. Object Identifiers

h2. TrippLite

The Tripp Lite UPS that was tested is model number SU1500RTXL2Ua. The MIBs provided on Tripp Lite CD work. It was noted that it takes about 30-45 seconds for UPS to update it's status variables (like battery charge, temperature and load status) on SNMPWEB card version 12.04.0040. After upgrading the card to latest version (12.04.0045), the delay is reduced to about 25-35 seconds. Thus, applications must take into consideration the delays for status updates from UPS. The SNMP version that worked with this model is SNMPv2c, version 1 does not work. Following are the TrippLite OIDs from Tripp Lite MIB:

h3. Turn off load

The OID .1.3.6.1.4.1.850.100.1.10.2.1.4.1 controls load 1 and OID .1.3.6.1.4.1.850.100.1.10.2.1.4.2 controls load 2. The snmp/web card reports that it is off after 10-30 seconds. This delay is part of snmpweb card design and cannot be modified/reduced.

Example (using Net-SNMP snmpset command) turn off load 1:<pre>
snmpset -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.4.1 i 1</pre>
Similarly, turning off load 2:<pre>
snmpset -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.4.2 i 1</pre>

h3. Turn on load

The OID .1.3.6.1.4.1.850.100.1.10.2.1.4.1 controls load 1 and OID .1.3.6.1.4.1.850.100.1.10.2.1.4.2 controls load 2. The load is turned on 15 seconds after this snmp set command is executed. This delay is a limitation on the SNMP web card.

Perform SNMP set operation with paramter 2 to turn on load. Example (using Net-SNMP snmpset command) turn on load 1:<pre>
snmpset -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.4.1 i 2</pre>
Similarly, turning on load 1:<pre>
snmpset -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.4.2 i 2</pre>

h3. Get the status of load X

There are a total of 3 load in TrippLite UPS. Load 1 and Load 2 are output loads and can be enabled/disabled. The third load is not controllable. The status of the three loads can be returned using the following OIDs:
* .1.3.6.1.4.1.850.100.1.10.2.1.2.1 : load 1 status
* .1.3.6.1.4.1.850.100.1.10.2.1.2.2 : load 2 status
* .1.3.6.1.4.1.850.100.1.10.2.1.2.3 : load 3 status
*NOTE:* The 30 second delay is a TrippLite web card limitation and thus must be taken into consideration when developing a project using this library. The results may be one of the two possible values: 1 for load off, 2 for load on.

Perform SNMP get operation to get the status of load 1. Example (using Net-SNMP snmpget command) to get load 1 status:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.2.1</pre>
Similarly, to get the status of load 2. Example (using Net-SNMP snmpget command) to get load 2 status:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.10.2.1.2.2</pre>

h3. Get the current temperature

The OID .1.3.6.1.4.1.850.100.1.2.2.0 returns the current temperature in Fahrenheit.

Perform SNMP get operation to get the UPS temperature. Example (using Net-SNMP snmpget command) to get temperature:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.4.1.850.100.1.2.2.0</pre>

h3. Get the current battery charge

The OID .1.3.6.1.2.1.33.1.2.4.0 returns the current battery charge. This value returns an integer value representing battery charge percentage.

Perform SNMP get operation to get the current battery charge. Example (using Net-SNMP snmpget command) to get battery charge:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.2.1.33.1.2.4.0</pre>

h3. Get the input voltage

The OID .1.3.6.1.2.1.33.1.3.3.1.3.1 returns the current input voltage. This value returns an integer value representing input voltage.

Perform SNMP get operation to get the current input voltage. Example (using Net-SNMP snmpget command) to get input voltage:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.2.1.33.1.3.3.1.3.1</pre>

h3. Get the output voltage

The OID .1.3.6.1.2.1.33.1.4.4.1.2.1 returns the current output voltage. This value returns an integer value representing output voltage.

Perform SNMP get operation to get the current output voltage. Example (using Net-SNMP snmpget command) to get output voltage:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.2.1.33.1.4.4.1.2.1</pre>

h3. Get the output load

The OID .1.3.6.1.2.1.33.1.4.4.1.5 returns the current output load. This value returns an integer value representing output load.

Perform SNMP get operation to get the current output load. Example (using Net-SNMP snmpget command) to get output load:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.2.1.33.1.4.4.1.5</pre>

h3. Get the battery status

The OID .1.3.6.1.2.1.33.1.2.1.0 returns the current battery status. This value returns an integer value representing battery status.

Perform SNMP get operation to get the current battery status. Example (using Net-SNMP snmpget command) to get battery status:<pre>
snmpget -v 2c -c <secret> <ip addr> .1.3.6.1.2.1.33.1.2.1.0</pre>