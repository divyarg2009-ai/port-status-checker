import socket

COMMON_PORTS = {
    20: "FTP (Data)",
    21: "FTP (Control)",
    22: "SSH",
    23: "Telnet",
    25: "SMTP",
    53: "DNS",
    80: "HTTP",
    110: "POP3",
    143: "IMAP",
    443: "HTTPS",
    3306: "MySQL",
    3389: "RDP",
    5432: "PostgreSQL",
    8080: "HTTP-Alt"
}

def check_port(host: str, port: int, timeout: float = 2.0) -> tuple[bool, str]:
    """
    Checks whether a TCP port is open or closed on the specified host.
    Returns a tuple of (is_open, status_message).
    """
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
            sock.settimeout(timeout)
            result = sock.connect_ex((host, port))
            if result == 0:
                return True, "OPEN"
            return False, "CLOSED / FILTERED"
    except socket.gaierror:
        return False, "ERROR: Hostname could not be resolved."
    except socket.timeout:
        return False, "CLOSED / TIMED OUT"
    except OSError as err:
        return False, f"ERROR: {err}"


def main():
    print("=== Port Status Checker ===")
    host = input("Enter target host or IP (press Enter for 127.0.0.1): ").strip()
    if not host:
        host = "127.0.0.1"

    port_input = input("Enter port number (1-65535): ").strip()

    # Validate port number
    if not port_input.isdigit():
        print("Error: Please enter a valid numeric port.")
        return

    port = int(port_input)
    if not (1 <= port <= 65535):
        print("Error: Port number must be between 1 and 65535.")
        return

    print(f"\nScanning {host} on port {port}...")
    is_open, status = check_port(host, port)
    service = COMMON_PORTS.get(port, "Unknown / Custom Service")

    print(f"Host    : {host}")
    print(f"Port    : {port} ({service})")
    print(f"Status  : {status}")


if __name__ == "__main__":
    main()
