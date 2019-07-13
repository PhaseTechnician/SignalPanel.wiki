# Adapter
## HeaderAdapter
This is the easiest way to descrip the upload message.  
For example, the upload message is like this:       
> Lable,hello signal;Temp,23; 

Then single phrasing will separate message to two reports.
+ Lable,hello signal
+ Temp,23  

Then we get keys and values in string.
Apply interface will find the display plugs who has the paired spare string.If successfulil find one plug, value string will be transform to the correct type vale and apply to the plug.
