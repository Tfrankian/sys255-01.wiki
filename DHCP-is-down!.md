I started by going to the server manager, fs01, and clicking on add roles and features, added DHCP server in the features selection area and downloading what was necessary. I then started the same way but went to ad01, features area, and added DHCP server tools from the Role Administration drop down. I then created a new scope under fs01 by right clicking on the server clicking DHCP manager, then right clicking on Ipv4 -> new scope. for the new scope i added this information:

scope name: office
Start IP address: 10.0.5.100
End IP address: 10.0.5.150
Length: 24
Router: 10.0.5.2