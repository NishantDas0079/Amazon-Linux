# Linux Terminal Projects Pack

A collection of simple but powerful terminal-based projects built on an Amazon Linux EC2 instance.
Perfect for practicing Linux, Python, APIs, system monitoring, and CLI app development.

This pack includes:

System Dashboard (htop-style monitor)

5-Day Weather App (API-based)

Quote Bot (Local CLI)

Rich Currency Converter (Colorful CLI app)

All projects are built directly inside an EC2 instance using pure Linux commands + Python.

# 1. Introduction to CLI Projects

# CLI (Command Line Interface) tools are lightweight programs executed through the terminal.
They are incredibly useful because they:

Run fast even on small servers

Teach OS-level fundamentals

Require zero GUI

Are ideal for EC2 and cloud workflows

Are easy to package or automate

This repo demonstrates how to create real, working CLI tools from scratch using beginner-friendly Python code and Amazon Linux commands.

# 2. EC2 + Amazon Linux Setup
Launch an EC2 Instance

AMI: Amazon Linux 2023

Instance type: t2.micro (free-tier)

Storage: 8–16 GB

Allow SSH (port 22)

Connect via PuTTY / SSH

Default username for Amazon Linux:
```
ec2-user
```
```
ssh -i your-key.pem ec2-user@<public-ip>
```

# 3. Install All Required Packages
Update packages

```
sudo yum update -y
```

```
sudo yum install python3 -y
```

```
sudo yum install python3-pip -y
```

```
sudo yum install git -y
```

```
pip3 install requests
```

```
pip3 install rich
```

# 4. Project 1 — System Dashboard

A tiny system-monitor tool using psutil.

Install psutil
```
pip3 install psutil
```

```
nano system_dashboard.py
```

```
import psutil
import time

while True:
    cpu = psutil.cpu_percent()
    ram = psutil.virtual_memory().percent
    disk = psutil.disk_usage('/').percent

    print("\n=== System Dashboard ===")
    print(f"CPU Usage : {cpu}%")
    print(f"RAM Usage : {ram}%")
    print(f"Disk Usage: {disk}%")

    time.sleep(2)
```

```
python3 system_dashboard.py
```

# 5. Project 2 — 5-Day Weather Forecast App

Uses OpenWeatherMap API.
```
pip3 install requests
```

```
nano weather_app.py
```

```
import requests

API_KEY = "YOUR_API_KEY"
CITY = "Delhi"

url = f"https://api.openweathermap.org/data/2.5/forecast?q={CITY}&appid={API_KEY}&units=metric"

response = requests.get(url)

if response.status_code != 200:
    print("Error fetching weather data")
    exit()

data = response.json()

print(f"\n5-Day Weather Forecast for {CITY}\n")

for entry in data["list"][:5]:
    time = entry["dt_txt"]
    temp = entry["main"]["temp"]
    desc = entry["weather"][0]["description"]

    print(f"{time} — {temp}°C — {desc}")
```

```
python3 weather_app.py
```

# 6. Project 3 — Terminal Quote Bot (Local CLI)

A fun local quote generator with color output.

```
nano quote_bot.py
```

```
import random

QUOTES = [
    "Dream big and dare to fail. – Norman Vaughan",
    "What you do today can improve all your tomorrows. – Ralph Marston",
    "It always seems impossible until it’s done. – Nelson Mandela",
]

def color(text, code):
    return f"\033[{code}m{text}\033[0m"

while True:
    print(color("\n=== Quote Bot ===", "96"))
    print("1) Random Quote")
    print("2) Exit")

    choice = input("Choose: ")

    if choice == "1":
        print(color(random.choice(QUOTES), "95"))
    elif choice == "2":
        break
    else:
        print(color("Invalid option", "91"))
```

```
python3 quote_bot.py
```

# 7. Project 4 — Rich CLI Currency Converter

A colorful CLI using the rich library.
```
pip3 install rich
```

```
nano currency_converter.py
```

```
from rich.console import Console
from rich.table import Table

RATES = {
    "USD": 83.2,
    "EUR": 89.1,
    "JPY": 0.56
}

console = Console()

while True:
    console.print("\n[bold cyan]Currency Converter[/]")
    console.print("[yellow]Supported: USD, EUR, JPY[/]")

    src = input("From: ").upper()
    target = input("To: ").upper()
    amount = float(input("Amount: "))

    if src not in RATES or target not in RATES:
        console.print("[red]Invalid currency[/]")
        continue

    result = (amount / RATES[src]) * RATES[target]

    table = Table(title="Conversion Result")
    table.add_column("From")
    table.add_column("To")
    table.add_column("Converted Amount")

    table.add_row(f"{amount} {src}", target, f"{result:.2f}")

    console.print(table)

    again = input("Convert again? (y/n): ")
    if again.lower() != "y":
        break
```

```
python3 currency_converter.py
```


# 8. Advantages of Terminal Projects

Extremely lightweight — ideal for EC2 free tier

Great for automation

Fast to test and deploy

Help build real OS-level skills

Perfect foundation for DevOps, backend, cloud roles

Portable across Linux distros

Easy to turn into APIs or microservices later




# 9. Conclusion

This project pack gives you hands-on experience with:

Amazon Linux

Python scripting

CLI development

System monitoring

API integration

Rich terminal output
