# pslog

`pslog` was created as a way to consolidate the different output streams PowerShell offers along with the `add-content` functionality for writing to files.  It provides an easy, streamlined approach with only a few cmdlets necessary to output any output stream to a file, along with directing that output to your terminal as well.

### How it Works
 
`pslog` leverages global variables to define a log location and a log level.  Log location is where the log file will be placed and written to, whereas the log level is the level of logging you want output to console / written to said log file.  Depending on which level of logging you specify, you will only get a subset of logs out to your console / written to log file.  These levels are:

- Error
- Warning
- Information
- Verbose
- Debug

So for example, if you set `Warning` as your log level, you will only get `Warning` and `Error` messages out to your console / written to your log file.  If you set `Verbose` you will get `Error`, `Warning`, `Information`, and `Verbose`.  If you set `Debug` you will get all log types.

### Importing the Module

`pslog` can be placed in any `PSModulePath` to [allow for implicit use](https://learn.microsoft.com/en-us/powershell/scripting/developer/module/importing-a-powershell-module?view=powershell-7.3#implicitly-importing-a-module-powershell-30) without the need to manual import.  If the module is not in any of the `PSModulePath` locations, you can import it manually using the [standard module import process in PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/developer/module/importing-a-powershell-module?view=powershell-7.3#importing-a-module-with-import-module-powershell-20).

### Setting the Log File location and Log Level

You can use the `set-pslog` cmdlet to set both the log file location and the log level.  

Example:

`set-pslog -LogFile "$home/test.log" -LogLevel Warning`

![image](https://user-images.githubusercontent.com/15183512/230687413-0de16d4c-ad6c-4018-92d6-fe1b5ef54432.png)


If you chose not to run `set-pslog` before running your first `write-pslog` cmdlet, a default logfile will be created in the users `$home` directory, and the `information` level of logging will be enabled.

### Writing the Logs

You can use the `write-pslog` cmdlet to write your logs.  

Example:

`write-pslog -OutStream Warning -Message "This is, your warning.  4 minute, warning."`

The above will write both out to your console, as well as the log file ONLY if the LogLevel is `Warning` or greater.  If you have `Error` set as your log level there will be no output for any `warning`,`information`,`verbose`, or `debug`, nor will anything write to the logfile from these output streams.  Only `error` logs will output in this case.  This gives the user control as to how granular of logs they want written, and the ability to change the level of logging if desired.

![image](https://user-images.githubusercontent.com/15183512/230687581-332ad746-63c4-486b-82d6-afb7ea811e45.png)

### Thanks for reading

Please feel free to give me any suggestions on how this could be improved.  This was written specific to some of my own use cases, so it might not make sense for other projects.  :blue_heart: