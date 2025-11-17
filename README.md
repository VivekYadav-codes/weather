# ☁️ Simple Weather Checker

This is a simple Python script that uses the `requests` library to fetch and display the current weather for a specified city using the `wttr.in` web service.

## 🚀 Getting Started

Follow these steps to set up and run the script on your machine.

### Prerequisites

You need to have **Python** installed on your system. This script was tested with Python 3.

### Installation

1.  **Clone the Repository (or create the file):**
    If this script is part of a larger project, you would clone the repository. If it's a standalone file, save the code as `weather_checker.py`.

2.  **Install Required Libraries:**
    This script relies on the `requests` library for making HTTP requests. Open your terminal or command prompt and install it using `pip`:

    ```bash
    pip install requests
    ```

### Usage

1.  **Run the script:**
    Execute the Python script from your terminal:

    ```bash
    python weather_checker.py
    ```

2.  **Enter City Name:**
    The script will prompt you to enter the name of the city you want to check:

    ```
    Enter city name:
    ```

    Type the city name (e.g., `London`, `Tokyo`, or `New York`) and press **Enter**.

### Example Output

If you enter `Paris`, the output will look similar to this (the exact weather condition will vary):


Weather: Paris: ☀️ +8°C

## 📜 The Code

For reference, here is the Python script (`weather_checker.py`):

```python
import requests

city = input("Enter city name: ")
# The format=3 parameter ensures a simple, one-line output.
url = f"[https://wttr.in/](https://wttr.in/){city}?format=3"

response = requests.get(url)
print("Weather:", response.text)
