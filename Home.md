### Introduction
Welcome to the DAXTools wiki! This quick reference of the commands in this module will get you startet. For more information check the page of each command. Jolly automation! \\[T]/

### Command index

## New-DAXAutorunXML
Creates an XML file that can be passed to ax32.exe to do stuff in silent mode. Currently supported are
* Full CIL compilation
* Database synchronization

# Examples:
> `PS C:\> New-DAXAutorunXML -AutorunAction CIL -Path C:\temp\autorun.xml -Log C:\temp\autorun_cil.log`

This will create an XML file which can be passed to ax32.exe to invoke a silent full CIL compilation. If ax32.exe is run with this XML as parameter, the results of this compilation (the ones you'd see in the clients info log) will be written to autorun_cil.log for later review.


