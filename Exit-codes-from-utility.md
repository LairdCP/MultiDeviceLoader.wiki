If MultiDeviceLoader is to be incorporated into an automated system, the exit code of the application can be used to determine if the process exited successfully or if an error occured. The full list of exit codes can be found in the main.h file and adapted as needed.

By default, the exit codes and their meanings are as follows:

	#define SUCCESS_CODE                            0  //Exit code if everything was successful
	#define ERROR_CODE_TOO_MANY_PORTS               1  //Exit code if too many ports have been specified on the command line
	#define ERROR_CODE_INVALID_DOWNLOAD_FILENAME    2  //Exit code if the specified download filename is not valid
	#define ERROR_CODE_INVALID_BAUD_RATE            3  //Exit code if the specified baud rate is not valid
	#define ERROR_CODE_NO_PORTS_PROVIDED            4  //Exit code if no ports have been provided
	#define ERROR_CODE_XCOMPILE_DETAILS_FAILED      5  //Exit code if an error occured getting the XCompiler details from the first module (Windows only)
	#define ERROR_CODE_INVALID_XCOMPILER            6  //Exit code if required XCompiler cannot be found (Windows only)
	#define ERROR_CODE_XCOMPILE_FAILED              7  //Exit code if XCompilation failed (Windows only)
	#define ERROR_CODE_XCOMPILE_FILE_INVALID        8  //Exit code if the file created by the XCompiler does not exist (Windows only)
	#define ERROR_CODE_FILE_NOT_DOWNLOADED          9  //Exit code if the file is missing from one or more of the modules
	#define ERROR_CODE_PORT_OPEN_FAILED             10 //Exit code if a port failed to opened and AllowPortFail is set to 0 or not set
	#define ERROR_CODE_NO_PARAMETERS                11 //Exit code if no parameters was supplied to the program
	#define ERROR_CODE_CHECKSUM_ERROR               12 //Exit code if an unknown response was returned whilst checking the module checksum
	#define ERROR_CODE_CHECKSUM_FAIL                13 //Exit code if module checksum does not match
	#define ERROR_CODE_DOWNLOAD_ERROR               14 //Exit code if an unknown response was returned whilst downloading a file to the module
	#define ERROR_CODE_DOWNLOAD_FAIL                15 //Exit code if an error was returned during a download
	#define ERROR_CODE_FILECLOSE_ERROR              16 //Exit code if an unknown response was returned whilst closing a file handle
	#define ERROR_CODE_FILECLOSE_FAIL               17 //Exit code if an error was returned whilst closing a file handle