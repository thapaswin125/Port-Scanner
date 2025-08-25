# Port-Scanner
A simple and efficient Python-based network port scanner that allows you to scan open ports on a target host or IP address. This tool is useful for network  administrators, cybersecurity enthusiasts, and developers who want to assess the security of their network or check available services.

## Features

- **Multiple Scanning Ranges**: Users can choose to scan well-known ports, registered ports, dynamic/private ports, or all ports.
- **Concurrent Scanning**: Utilizes multi-threading to scan multiple ports simultaneously, significantly speeding up the scanning process.
- **Customizable Output**: Users can specify an output file to save the scan results, either with an absolute or relative path.
- **Help Menu**: Includes a help menu that provides usage information and available options.
- **Keyboard Interrupt Handling**: Gracefully handles keyboard interrupts, allowing the user to stop the scan at any time.

## Usage

To use Port Scanner, you need to have Python installed on your system. Run the script from the command line, providing the target IP address and any desired options.

```bash
python3 port-scanner.py <IP_Address> [Option]
```

## Options

- -wn, --well-known: Scan for well-known ports (0-1023)
- -r, --registered: Scan for registered ports (1024-49151)
- -d, --dynamic: Scan for dynamic/private ports (49152-65535)
- -wnr: Scan for well-known and registered ports (0-49151)
- -f, --full: Scan for all ports (0-65535)
- -h, --help: Show the help message and exit
- -o, --output: Save the results to a specified path

## Examples

Scan well-known ports on a given IP address:

`python3 port-scanner.py 192.168.0.1 --well-known`

Save the scan results to a specific file:

`python3 port-scanner.py 192.168.0.1 -wn -o /path/to/folder/results.txt`

# Requirements

- Python 3.x
- Access to the network and permissions to perform port scanning

# Disclaimer

Ensure you have the necessary permissions to scan the target system. Unauthorized scanning can be illegal or considered malicious activity.
