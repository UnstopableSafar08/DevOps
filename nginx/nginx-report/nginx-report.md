# Nginx Backend and Reverse Proxy Report

**Author:** Sagar Malla  
**Version:** 1.0

## 1. Overview

`nginx_report.py` scans Nginx configuration files, finds configured backend
servers, and checks whether they are reachable.

It also lists reverse-proxy domains configured in Nginx.

## 2. What the script checks

- Scans `/etc/nginx/conf.d/` and its subdirectories for `*.conf` files.
- Finds backend servers from `proxy_pass` and `upstream` blocks.
- Tests backend TCP connectivity (Telnet-style check).
- Tests HTTP and HTTPS responses using `curl`.
- Uses a 3-second timeout for connection and HTTP checks.
- Lists configured reverse-proxy domains and their ports.
- Generates TXT, CSV, and Markdown reports in the `output/` directory.

## 3. Requirements

- Python 3
- `curl`
- Permission to read Nginx configuration files
- Network access to the configured backends

No third-party Python packages are required.

## 4. Run the script

Save the code below as `nginx_report.py`, then run:

```bash
python3 nginx_report.py
```

Reports are saved here:

```text
output/
├── output-report.txt
├── output-report.csv
└── output-report.md
```

## 5. Example output

```text
NGINX BACKEND CONNECTIVITY REPORT

BACKEND                       TELNET                        CURL
http://10.10.10.11:30012      CONNECTED                     HTTP 200
http://10.10.10.12:30012      CONNECTED                     HTTP 403
https://10.10.10.13:30443     CONNECTED                     HTTP 200
http://10.10.37.2:80          CONNECTED                     HTTP 200                      
http://10.10.69.11:80         CONNECTED                     HTTP 500                                          
http://10.10.69.22:5000       REFUSED                       CONNECTION REFUSED                                 
http://10.10.10.101:8080     CONNECTED                     CONNECTION RESET           
http://10.10.11.180:8080     ERROR: [Errno 113] No route to hostCONNECTION REFUSED            
http://10.10.11.180:9000     ERROR: [Errno 113] No route to hostCONNECTION REFUSED                     
http://10.10.12.171:9000     CONNECTED                     HTTP 403                      
http://10.10.12.19:1048      CONNECTED                     HTTP 404                                  
http://10.10.13.221:8081     TIMEOUT                       TIMEOUT                                            
https://10.10.69.11:443       CONNECTED                     HTTP 502                      
https://10.10.10.101:443     CONNECTED                     SSL/TLS ERROR                  


CONFIGURED REVERSE PROXY DOMAINS
http://api.example.com
http://qa.abc.np:8080
https://admin.abc.np
```

## 6. Notes

- `HTTP 200` means the backend returned a successful response.
- Other HTTP status codes, such as `403`, mean the backend responded but returned that status.
- `curl -k` skips TLS certificate verification. This script does not validate SSL certificates.
- Domain names are read from Nginx `server_name` and `listen` directives.
- The parser handles common static Nginx configurations; it is not a complete Nginx configuration parser.

## 7. Python script

```python
#!/usr/bin/env python3
"""Nginx backend and reverse-proxy connectivity report."""

# Author: Sagar Malla
# Version: 1.0
# Description: Check configured Nginx backends and reverse-proxy domains.

import csv
import re
import socket
import subprocess

from pathlib import Path
from urllib.parse import urlsplit

# ============================================================
# CONFIGURATION
# ============================================================

NGINX_DIR = Path("/etc/nginx/conf.d")
OUTPUT_DIR = Path("./output")

TCP_TIMEOUT = 3
CURL_TIMEOUT = 3
COL_WIDTH = 30

upstreams = {}
proxy_targets = set()
reverse_domains = set()


# ============================================================
# CONFIG FILE PARSING
# ============================================================

def read_config(file):
    content = file.read_text(errors="ignore")

    # Remove full-line comments
    content = re.sub(r"(?m)^\s*#.*$", "", content)

    return content


def extract_blocks(content, pattern):
    """
    Extract Nginx blocks using brace balancing.
    Supports nested blocks.
    """
    for match in re.finditer(pattern, content):
        start = match.end()
        depth = 1

        for i in range(start, len(content)):
            if content[i] == "{":
                depth += 1

            elif content[i] == "}":
                depth -= 1

                if depth == 0:
                    yield match, content[start:i]
                    break


# ============================================================
# UPSTREAM EXTRACTION
# ============================================================

def parse_server(server):
    server = server.strip()

    if server.startswith("unix:") or "$" in server:
        return None

    try:
        if server.startswith("["):
            host, port = server[1:].split("]:", 1)

        elif ":" in server:
            host, port = server.rsplit(":", 1)

        else:
            host, port = server, "80"

        return host, int(port)

    except (ValueError, IndexError):
        return None


def extract_upstreams(content):
    pattern = r'\bupstream\s+([\w.-]+)\s*\{'

    for match, block in extract_blocks(content, pattern):
        name = match.group(1)

        servers = re.findall(
            r'\bserver\s+([^;\s]+)',
            block
        )

        upstreams[name] = servers


# ============================================================
# PROXY_PASS EXTRACTION
# ============================================================

def extract_proxy_targets(content):
    pattern = r'\bproxy_pass\s+(https?://[^;\s]+)'

    for target in re.findall(pattern, content):
        try:
            url = urlsplit(target)

            host = url.hostname

            if not host or "$" in host:
                continue

            scheme = url.scheme.lower()

            port = url.port or (
                443 if scheme == "https" else 80
            )

            # Resolve upstream name
            if host in upstreams:

                for server in upstreams[host]:
                    backend = parse_server(server)

                    if backend:
                        backend_host, backend_port = backend

                        proxy_targets.add((
                            scheme,
                            backend_host,
                            backend_port
                        ))

            else:
                # Direct backend
                proxy_targets.add((
                    scheme,
                    host,
                    port
                ))

        except ValueError:
            continue


# ============================================================
# REVERSE PROXY DOMAIN EXTRACTION
# ============================================================

def extract_reverse_domains(content):
    """
    Extract server_name and associate it with listen directives.
    """

    pattern = r'\bserver\s*\{'

    for match, block in extract_blocks(content, pattern):

        domains = []

        for names in re.findall(
            r'\bserver_name\s+([^;]+);',
            block
        ):
            domains.extend(names.split())

        if not domains:
            continue

        listens = re.findall(
            r'\blisten\s+([^;]+);',
            block
        )

        # Default Nginx listen port
        if not listens:
            listens = ["80"]

        for listen in listens:
            parts = listen.split()

            if not parts:
                continue

            address = parts[0]

            if address.startswith("unix:"):
                continue

            try:
                if address.startswith("["):
                    port = int(address.rsplit(":", 1)[1])

                elif address.isdigit():
                    port = int(address)

                elif ":" in address:
                    port = int(address.rsplit(":", 1)[1])

                else:
                    port = 80

            except ValueError:
                continue

            # Detect HTTP / HTTPS
            scheme = (
                "https"
                if "ssl" in parts[1:] or port == 443
                else "http"
            )

            for domain in domains:

                if domain == "_" or domain.startswith("$"):
                    continue

                if port == 80 and scheme == "http":
                    url = f"http://{domain}"

                elif port == 443 and scheme == "https":
                    url = f"https://{domain}"

                else:
                    url = f"{scheme}://{domain}:{port}"

                reverse_domains.add(url)


# ============================================================
# CONNECTIVITY CHECKS
# ============================================================

def tcp_check(host, port):
    """
    TCP connectivity test (Telnet equivalent).
    """

    try:
        with socket.create_connection(
            (host, port),
            timeout=TCP_TIMEOUT
        ):
            return "CONNECTED"

    except ConnectionRefusedError:
        return "REFUSED"

    except ConnectionResetError:
        return "RESET"

    except socket.timeout:
        return "TIMEOUT"

    except OSError as e:
        return f"ERROR: {e}"


def curl_check(scheme, host, port):
    """
    HTTP / HTTPS connectivity test.
    """

    url_host = f"[{host}]" if ":" in host else host

    url = f"{scheme}://{url_host}:{port}/"

    command = [
        "curl",
        "-k",
        "-sS",
        "-o", "/dev/null",
        "-w", "%{http_code}",
        "--connect-timeout", str(CURL_TIMEOUT),
        "--max-time", str(CURL_TIMEOUT),
        url
    ]

    try:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=CURL_TIMEOUT + 1
        )

        if result.returncode == 0:
            return f"HTTP {result.stdout.strip()}"

        errors = {
            6: "DNS FAILED",
            7: "CONNECTION REFUSED",
            28: "TIMEOUT",
            35: "SSL/TLS ERROR",
            52: "EMPTY RESPONSE",
            55: "SEND ERROR",
            56: "CONNECTION RESET"
        }

        return errors.get(
            result.returncode,
            f"CURL ERROR {result.returncode}"
        )

    except subprocess.TimeoutExpired:
        return "TIMEOUT"

    except FileNotFoundError:
        return "CURL NOT INSTALLED"


# ============================================================
# SCAN CONFIGURATIONS
# ============================================================

def scan_configs():

    files = sorted(NGINX_DIR.rglob("*.conf"))

    # Pass 1: Collect upstream definitions
    for file in files:
        content = read_config(file)
        extract_upstreams(content)

    # Pass 2: Resolve proxy_pass and reverse domains
    for file in files:
        content = read_config(file)

        extract_proxy_targets(content)
        extract_reverse_domains(content)

    return files


# ============================================================
# REPORT GENERATION
# ============================================================

def generate_reports(results, files):

    OUTPUT_DIR.mkdir(
        parents=True,
        exist_ok=True
    )

    txt_file = OUTPUT_DIR / "output-report.txt"
    csv_file = OUTPUT_DIR / "output-report.csv"
    md_file = OUTPUT_DIR / "output-report.md"

    separator = "=" * (COL_WIDTH * 3)

    def table_row(a, b, c):
        return (
            f"{a:<{COL_WIDTH}}"
            f"{b:<{COL_WIDTH}}"
            f"{c:<{COL_WIDTH}}"
        )

    # --------------------------------------------------------
    # TXT REPORT
    # --------------------------------------------------------

    with txt_file.open("w") as f:

        f.write("NGINX BACKEND CONNECTIVITY REPORT\n")
        f.write("=" * 90 + "\n\n")

        f.write(f"Config directory : {NGINX_DIR}\n")
        f.write(f"Config files     : {len(files)}\n")
        f.write(f"Upstream blocks  : {len(upstreams)}\n")
        f.write(f"Unique backends  : {len(results)}\n")
        f.write(f"Reverse domains  : {len(reverse_domains)}\n\n")

        f.write(separator + "\n")
        f.write(
            table_row("BACKEND", "TELNET", "CURL") + "\n"
        )
        f.write(separator + "\n")

        for item in results:
            f.write(table_row(*item) + "\n")

        f.write(separator + "\n\n")

        f.write("CONFIGURED REVERSE PROXY DOMAINS\n")
        f.write("=" * 50 + "\n")

        for domain in sorted(reverse_domains):
            f.write(domain + "\n")

        f.write("\n" + "=" * 90 + "\n")

    # --------------------------------------------------------
    # CSV REPORT
    # --------------------------------------------------------

    with csv_file.open("w", newline="") as f:

        writer = csv.writer(f)

        writer.writerow([
            "BACKEND",
            "TELNET",
            "CURL"
        ])

        for item in results:
            writer.writerow(item)

        writer.writerow([])
        writer.writerow(["CONFIGURED REVERSE PROXY DOMAINS"])
        writer.writerow(["DOMAIN"])

        for domain in sorted(reverse_domains):
            writer.writerow([domain])

    # --------------------------------------------------------
    # MARKDOWN REPORT
    # --------------------------------------------------------

    with md_file.open("w") as f:

        f.write("# Nginx Backend Connectivity Report\n\n")

        f.write(f"- Config directory: `{NGINX_DIR}`\n")
        f.write(f"- Config files: {len(files)}\n")
        f.write(f"- Upstream blocks: {len(upstreams)}\n")
        f.write(f"- Unique backends: {len(results)}\n")
        f.write(f"- Reverse domains: {len(reverse_domains)}\n\n")

        f.write("## Backend Connectivity\n\n")

        f.write("| Backend | Telnet | CURL |\n")
        f.write("|---|---|---|\n")

        for backend, telnet, curl in results:
            f.write(
                f"| `{backend}` | {telnet} | {curl} |\n"
            )

        f.write("\n## Configured Reverse Proxy Domains\n\n")

        for domain in sorted(reverse_domains):
            f.write(f"- `{domain}`\n")

        f.write("\n")

    print("\nReports generated:")
    print(f"TXT : {txt_file}")
    print(f"CSV : {csv_file}")
    print(f"MD  : {md_file}")


# ============================================================
# MAIN
# ============================================================

def main():

    if not NGINX_DIR.exists():
        print(f"Nginx directory not found: {NGINX_DIR}")
        return

    print("\nScanning Nginx configurations...\n")

    files = scan_configs()

    print(f"Config files     : {len(files)}")
    print(f"Upstream blocks  : {len(upstreams)}")
    print(f"Unique backends  : {len(proxy_targets)}")
    print(f"Reverse domains  : {len(reverse_domains)}")

    results = []

    print("\nChecking backend connectivity...\n")

    separator = "=" * (COL_WIDTH * 3)

    print(separator)

    print(
        f"{'BACKEND':<{COL_WIDTH}}"
        f"{'TELNET':<{COL_WIDTH}}"
        f"{'CURL':<{COL_WIDTH}}"
    )

    print(separator)

    for scheme, host, port in sorted(proxy_targets):

        backend = f"{host}:{port}"

        telnet = tcp_check(host, port)
        curl = curl_check(scheme, host, port)

        display_backend = f"{scheme}://{backend}"

        row = (
            display_backend,
            telnet,
            curl
        )

        results.append(row)

        print(
            f"{display_backend:<{COL_WIDTH}}"
            f"{telnet:<{COL_WIDTH}}"
            f"{curl:<{COL_WIDTH}}"
        )

    print(separator)

    # --------------------------------------------------------
    # REVERSE PROXY DOMAINS
    # --------------------------------------------------------

    print("\nCONFIGURED REVERSE PROXY DOMAINS")
    print("=" * 50)

    for domain in sorted(reverse_domains):
        print(domain)

    # --------------------------------------------------------
    # GENERATE REPORTS
    # --------------------------------------------------------

    generate_reports(results, files)

    print("\nConnectivity checks completed.\n")


if __name__ == "__main__":
    main()
```
