To use MultiDeviceLoader, various options need to be passed to it as described:

### RunOnExit=n

Specifies if the application should be executed on the modules after it has been downloaded: 1 = run application when downloaded, 0 = do not run application when downloaded

### EraseFS=n

Specifies if the file-systems on the modules should be cleared before the file download is initiated: 1 = erase file-system, 0 = do not erase file-system

### XCompile=n

Specifies type of file download: 1 = XCompile source and download application (Windows only), 0 = download application as-is

### FlowControl=n

Specifies the mode of flow control for each module: 1 = Hardware flow control, 2 = Software flow control, 0 = No flow control

### Baud=n

Specifies the Baud rate to connect to the modules at: 300-921600. 9600 is default for BL600/BL620 and 115200 is default for BT900/BL652/RM1xx.

### DownloadFile=n

Specifies the path and filename of the file to XCompile/download

### RenameFile=n

Specifies the name to store the file as on the module (optional).

### PortFile=n

Specifies the path and filename to a port configuration file (not needed if Port=n is used). For information on a port file layout, [check the wiki page](https://github.com/LairdCP/MultiDeviceLoader/wiki/Port-File)

### Port=n

Specifies a port to use (can be specified multiple times for additional ports), Windows: COM[1-255], Linux: /dev/[device] \(not needed if PortFile=n is used). Up to 10 ports may be specified.

### Verbose=n

Specifies the verbosity of the output: 0 = none, 1 = normal, 2 = extra

### Verify=n

Specifies if any file verification should be performed: 0 = none, 1 = checks file exists on module after download, 2 = check using checksum, 3 = checks file exists on module and checks using checksum

### XCompDir=n

Specifies the directory to XCompilers (Windows only), needs to end with a slash and should use forward slashes, e.g. D:/directory/

### AllowPortFail=n

Specifies what happens if a port fails to open: 1 = continue running if some ports fail to open, 0 = quit program if any ports fail to open (default)

### FWRHSize=n

Number of bytes to write per line to target devices. If a BL620-US is being used on GNU/Linux then setting this value to 50 might be required (default is 72, must be a multiple of 2).

### OpenMode=n

Specifies how files are opened on modules: 0 = open files normally (will fail if file already exists), 1 = delete file before opening

### DownloadCheck=n

Specifies if download progress is checked whilst downloading to modules: 0 = do not check download progress (pre-v1.04 behaviour), 1 = check for error responses when downloading files (recommended)