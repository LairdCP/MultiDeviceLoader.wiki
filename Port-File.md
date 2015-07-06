A port file is one method of specifying which ports to use to download files on, this can be useful if there are sets of devices to program, e.g. a set of BL600s and a set of BT900s, one configuration file can be for the BL600 modules and the other for the BT900 files which saves specifying the module ports as command line arguments.

A port file is a simple ini file with the following structure for Windows:

	[General]
	Port1=COM2
	Port2=COM18
	...
	Port5=COM130

A Linux equivalent:

	[General]
	Port1=/dev/ttyUSB1
	Port2=/dev/ttyUSB17
	...
	Port5=/dev/ttyUSB129

Up to 10 ports may be present in the file, Port1-Port10.