# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
EX01 Developing a Simple Webserver

Date: 30-11-2026

AIM:

To develop a simple webserver to serve html pages and display the configuration details of laptop.

DESIGN STEPS:

Step 1: HTML content creation.
Create an HTML page with a table that shows the laptop details (computer name, operating system, processor, etc.).

Step 2: Design of webserver workflow.
The browser (client) sends an HTTP GET request, the server collects the laptop details, builds the HTML page and sends it back as the response.

Step 3: Implementation using Python code.
Use the http.server module to create the server and the platform, socket and os modules to read the laptop configuration.

Step 4: Serving the HTML pages.
Run the program and open http://localhost:8000 in a browser. The server sends the HTML page.

Step 5: Testing the webserver.
Check that the page loads in the browser and shows the correct laptop details.

# PROGRAM:
OUTPUT:from http.server import HTTPServer, BaseHTTPRequestHandler
import platform
import socket
import os


def get_config():
    return {
        "Computer Name": socket.gethostname(),
        "Operating System": platform.system() + " " + platform.release(),
        "OS Version": platform.version(),
        "Architecture": platform.machine(),
        "Processor": platform.processor() or "Not available",
        "CPU Cores": os.cpu_count(),
        "Python Version": platform.python_version(),
    }


def build_page():
    rows = ""
    for name, value in get_config().items():
        rows += f"<tr><td>{name}</td><td>{value}</td></tr>\n"

    return f"""<!DOCTYPE html>
<html>
<head>
  <title>Laptop Configuration</title>
  <style>
    body {{ font-family: Arial, sans-serif; margin: 40px; }}
    table {{ border-collapse: collapse; width: 60%; }}
    th, td {{ border: 1px solid #333; padding: 10px; text-align: left; }}
    th {{ background-color: #2c3e50; color: white; }}
  </style>
</head>
<body>
  <h1>Laptop Configuration Details</h1>
  <table>
    <tr><th>Property</th><th>Value</th></tr>
    {rows}
  </table>
</body>
</html>"""


class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        content = build_page().encode("utf-8")
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(content)))
        self.end_headers()
        self.wfile.write(content)


server_address = ("", 8000)
httpd = HTTPServer(server_address, MyHandler)
print("Server running at http://localhost:8000")
httpd.serve_forever()

Run the program in the VS Code terminal with python laptop_server.py, then open http://localhost:8000 in your browser. Take a screenshot of two things and paste them here:

The terminal showing "Server running at http://localhost:8000"
The browser page showing the laptop configuration table

I can't produce this screenshot for you. The table shows your own laptop's details, and the server I tested ran on a different machine.

RESULT:

The program for implementing simple webserver is executed successfully
The program for implementing simple webserver is executed successfully.
