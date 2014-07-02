# Defining System Properties on the Command Line
`java -DsystemPropertyKey=value ...`

# Defining System Properties with Tomcat
## Linux
Create `tomcat-dir/bin/setenv.sh`

Add line:
`CATALINA_OPTS="$CATALINA_OPTS -DsystemPropertyKey=value"`

## Windows
Create `tomcat-dir\bin\setenv.bat`

Add line:
`set CATALINA_OPTS=%CATALINA_OPTS% -DsystemPropertyKey=value`

# Defining System Properties with JBoss
Edit standalone.xml:
```
<system-properties> 
    ... 
    <property name="systemPropertyKey" value="value"/>
    ...
</system-properties> 
```