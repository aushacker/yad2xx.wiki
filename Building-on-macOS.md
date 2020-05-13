1 December 2014 (orig. Yosemite)

Updated 13 May 2016 (El Capitan)<br/>
Updated 13 May 2020 (Catalina)

To build yad2XX from source on OS X you need to install and configure several tools to build the two modules, the Java Library (.jar file) and the Native Library (.jnilib).

## Java Library
Install the following software, parenthesised values have been tested:
1. Java 8 (1.8.0_92-b14, 1.8.0_251-b08)
2. Maven 3 (3.3.3, 3.6.3)
3. Xcode (7.3.1, 11.4.1) (installs gcc and git client)

Update the shell PATH (Environment Variables) manually to include the install locations (~/.bash_profile) e.g:<br/>
JAVA_HOME=\`/usr/libexec/java_home -v 1.8\`<br/>
MAVEN_HOME=/usr/local/apache/apache-maven-3.6.3<br/>
PATH=$PATH:$JAVA_HOME/bin:$MAVEN_HOME/bin

You can sanity check your setup from the OS X Terminal:
1. "java -fullversion" -> outputs the Java version you've configured
2. "mvn --version" -> ditto for Maven

Checkout the source code and build:
1. Open an OS X Terminal window
2. Change to your work directory e.g. "cd /Users/me/workspace"
3. "git clone https://github.com/aushacker/yad2xx.git"
4. Navigate into the checked out project, e.g. "cd yad2xx"
5. "mvn install"

First time through this will take a while because Maven will download and cache its plugins. You should ultimately get a FAILURE attempting to build the native library but the top level and Java Library modules should indicate SUCCESS.

If other errors occur then first check the steps above. If it still fails then raise a ticket.

## Native Library
The Native library (.jnilib) needs a C compiler and the FTDI supplied driver files for the D2XX library.

Install:
1. FTDI D2XX Driver (1.2.2)

The install process for the FTDI driver is completely manual, follow the ReadMe.rtf.

Once the driver files in /usr/local/include and /usr/local/lib are created the build should run to completion. The native interface library will be in yad2xx/yad2xxJnilib/target.

The Java native library needs to be copied where the JVM can find it. Execute:

"sudo cp libFTDIInterface.jnilib /Library/Java/Extensions"
