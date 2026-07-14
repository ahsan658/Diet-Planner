import subprocess
import threading
import re

url = None

def tunnel():
    global url

    process = subprocess.Popen(
        [
            "./cloudflared-linux-amd64",
            "tunnel",
            "--url",
            "http://localhost:8501"
        ],
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
        text=True
    )

    for line in process.stdout:

        print(line, end="")

        match = re.search(r"https://[-a-zA-Z0-9]+\.trycloudflare\.com", line)

        if match:
            url = match.group(0)
            print("\n\nOPEN THIS LINK:\n")
            print(url)
            break

thread = threading.Thread(target=tunnel)
thread.start()
