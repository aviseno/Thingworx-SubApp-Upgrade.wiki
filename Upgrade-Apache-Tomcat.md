## Apache Tomcat Upgrade

**Steps**

1. **Download Apache Tomcat**

    [Download Latest Apache Tomcat 9 Version](https://tomcat.apache.org/download-90.cgi)
2. **Stop Thingworx Windows Service**
3. **Backup <E:\PTC\ThingWorxFoundation\tomcat> folder somewhere else**
4. **Delete both folders below**
     * <thingworx installation path>\tomcat\apache-tomcat-9.0.78
     * <thingworx installation path>\tomcat\current
5. **Copy&Paste latest Apache Tomcat folder version to <thingworx installation path>\tomcat**
6. **Create 'current' link folder to the latest apache tomcat folder as previous step 5**
     * Open CMD on <thingworx installation path>\tomcat folder path
     * Run below script on CMD 'mklink /j "<thingworx installation path>\tomcat\current" "<thingworx installation path>\tomcat\apache-tomcat-9.0.78"'

         * mklink /j "E:\PTC\ThingWorxFoundation\tomcat\current" "E:\PTC\ThingWorxFoundation\tomcat\apache-tomcat-9.0.78"

7. **Open CMD as Administrator**
     * run below script to delete existing service on Window service

         * sc delete Thingworx-Foundation
8. **Open previous backup apache tomcat folder and copy below file to the latest tomcat folder on "<thingworx installation path>\tomcat\apache-tomcat-9.0.78\bin"**
         
         * tomcat_windows_service.bat
9. **Run "tomcat_windows_service.bat" from Administrator CMD. Run below script**

         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\bin\tomcat_windows_service.bat
10. **Copy both file below from previous backup Apache Tomcat folder to latest tomcat folder on Thingworx directory**

         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\webapps\Thingworx 
         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\webapps\Thingworx.war

11. **Copy this four files below from previous backup Apache Tomcat folder to latest tomcat folder on Thingworx directory**

         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\conf\server.cert
         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\conf\server.key
         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\conf\server.xml
         * <thingworx installation path>\tomcat\apache-tomcat-9.0.78\conf\web.xml

11. **Start Thingworx Window service and check if Thingworx Composer running or not**









