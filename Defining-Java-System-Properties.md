# On the Command Line
`java -DsystemPropertyKey=value ...`

# With Tomcat
## Linux
Create `tomcat-dir/bin/setenv.sh`

Add line:
`CATALINA_OPTS="$CATALINA_OPTS -DsystemPropertyKey=value"`

## Windows
Create `tomcat-dir\bin\setenv.bat`

Add line:
`set CATALINA_OPTS=%CATALINA_OPTS% -DsystemPropertyKey=value`

# With JBoss
Edit standalone.xml:
```
<system-properties> 
    ... 
    <property name="systemPropertyKey" value="value"/>
    ...
</system-properties> 
```