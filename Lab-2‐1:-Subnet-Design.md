In this lab, we focused on designing a network for a school and building it in Packet Tracer. The network had specific VLAN requirements and needed to be configured step by step. Here, I'll document the key commands and actions taken during the lab:

Commands to navigate different modes on a Cisco Switch/Router:

To access privileged EXEC mode: enable
To enter global configuration mode: configure terminal or config t
To enter interface configuration mode: interface [interface_type] [interface_number]
You know which mode you're in based on the prompt. For example, Switch> indicates user EXEC mode, Switch# indicates privileged EXEC mode, and Switch(config)# indicates global configuration mode.

Commands to create VLANs on a switch:

To enter VLAN database mode: vlan database
To create VLANs: vlan [VLAN_ID] name [VLAN_NAME]
To exit VLAN database mode: exit
Setting access and trunk ports on a switch:

To configure an access port: switchport access vlan [VLAN_ID]
To configure a trunk port: switchport mode trunk and switchport trunk allowed vlan [VLAN_LIST]
Configure interfaces in "ranges":

To configure multiple ports simultaneously: interface range FastEthernet0/x-y
To define the VLAN for all ports in the range: switchport access vlan [VLAN_ID]
Now, addressing the main question for this tech journal entry:

How do you know what mode you are in when working with Cisco switches or routers, and why is it important?

Knowing the mode you are in while working with Cisco switches or routers is crucial because each mode serves a specific purpose and allows different levels of configuration. Here's how you can identify the mode:

User EXEC mode: Indicated by a Switch> prompt. In this mode, you can view but not modify the configuration. It's important because it allows basic monitoring and troubleshooting without the risk of making unauthorized changes.

Privileged EXEC mode: Indicated by a Switch# prompt. In this mode, you have elevated privileges and can perform most configuration changes and administrative tasks. It's essential for managing and configuring the device.

Global Configuration mode: Indicated by a Switch(config)# prompt. This mode allows you to make global configuration changes affecting the entire device, such as creating VLANs or configuring routing protocols. It's where you apply changes that affect the overall behavior of the device.

Interface Configuration mode: Indicated by a Switch(config-if)# prompt. This mode allows you to configure specific interfaces (e.g., Ethernet ports). It's crucial for customizing port settings, including VLAN assignments and access/trunk configurations.

Being aware of these modes helps prevent accidental changes to critical settings and ensures that you work in the appropriate context when configuring a network device. It's a fundamental skill for network administrators and engineers working with Cisco devices.




