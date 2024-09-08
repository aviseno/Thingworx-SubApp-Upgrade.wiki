## Java Upgrade for instance that do not consist bidirectional federation connection

**Steps**

1. **Download Amazon Coretto**

    [Download JDK](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/downloads-list.html)
2. **Stop Thingworx Windows Service**
3. **Run&Install JDK.msi file**
4. **Update the following system environment variables to point to the new Java version**
     * JAVA_HOME: should point to <java_installation_directory>
     * Path: ensure JAVA_HOME/bin is appended to the Path system environment variable**
5. **Ensure there are no references to the old Java version in the system environment variables detailed in step 4**
6. **Update Java version in Tomcat**
     * Open Configure Tomcat or <tomcat_home>/bin/tomcat9w.exe
     * If the ThingWorx Foundation installer was used for initial installation of ThingWorx, run the following command for starting the Tomcat Configure tool
         * " tomcat9w.exe //ES//ThingWorx-Foundation "

     * Select the Java tab
     * In the Java Virtual Machine field, update the path for the jvm.dll
     * Click Apply 
     * Hit OK
7. **Start Thingworx Windows Service**
8. **Validate ThingWorx comes up**




## Java Upgrade for instance that consist bidirectional federation connection

**Steps**

1. **Download Amazon Coretto**

    [Download JDK](https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/downloads-list.html)
2. **Stop Thingworx Windows Service**
3. **Run&Install JDK.msi file**
4. **Update the following system environment variables to point to the new Java version**
     * JAVA_HOME: should point to <java_installation_directory>
     * Path: ensure JAVA_HOME/bin is appended to the Path system environment variable**
5. **Ensure there are no references to the old Java version in the system environment variables detailed in step 4**
6. **Update Java version in Tomcat**
     * Open Configure Tomcat or <tomcat_home>/bin/tomcat9w.exe
     * If the ThingWorx Foundation installer was used for initial installation of ThingWorx, run the following command for starting the Tomcat Configure tool
         * " tomcat9w.exe //ES//ThingWorx-Foundation "

     * Select the Java tab
     * In the Java Virtual Machine field, update the path for the jvm.dll
     * Click Apply 
     * Hit OK
7. **Start Thingworx Windows Service**
8. **Validate ThingWorx comes up**
9. **Get cert for both server domain**
10. **JDK trust both of those JDK**
     * Copy and paste the certificate(s) to the <jdk_home>\lib\security folder for each server(s)
     * Open CMD as Administrator, change directory to <jdk_home>\lib\security folder
     * Run the following command to open keytool list and paste it to a txt file:
         * " keytool -list -cacerts > keytool_list.txt "

     * Fill in the password required (it should be "changeit", if its not use the credentials from CS team provided)
     * Open the keytool_list.txt, and check/find the corresponding certificates for the server(s)
     * If it's not found, trust the certificate by running the following command:
         * " keytool -importcert -file "<jdk_home>\lib\security\<certificate_file_name>" -alias <certificate_alias_name> -keystore  "<jdk_home>\lib\security\cacerts" "

         * example command: " keytool -importcert -file "E:\Amazon Corretto\jdk11.0.20_8\lib\security\ServerA.cer" -alias ServerA -keystore  "E:\Amazon Corretto\jdk11.0.20_8\lib\security\cacerts" "

     * Run the keytool_list to txt file command again, and check/find the imported certificate
11. **Check the federation status in each server(s)**
     * FederationSubsystem -> Services -> GetAllActiveSubscriptions (to check connection to the subscribed server(s))
     * FederationSubsystem -> Services -> GetAllActiveSubscriptions (to check connection of the server(s) which subscribe to this server)






