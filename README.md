# 🚀 JSON API Fetcher

Welcome to the **JSON API Fetcher**! This project is a sleek, lightweight Python script designed to interact with the [JSONPlaceholder](https://jsonplaceholder.typicode.com/) API. It fetches post data, parses the JSON response, and gracefully displays the latest titles in your terminal. Perfect for testing API connectivity or as a boilerplate for data fetching tasks.

## 🌟 Features

*   **REST API Integration**: Connects seamlessly to external APIs.
*   **Error Handling**: Robust error checking ensures you know when something goes wrong.
*   **Data Parsing**: Efficiently parses JSON data into usable Python objects.
*   **Clean Output**: limiting output to the top 5 results to keep your terminal tidy.

## 🛠️ Usage Guide

Follow the steps below to get up and running in seconds.

### 1. Setup Environment

First, navigate to the project directory and set up a virtual environment to keep things clean.

```bash
# Navigate to the main folder
cd /path/to/main/folder

# Create a virtual environment named 'venv'
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate
```

### 2. Install Dependencies

You can install the necessary libraries directly or from the requirements file.

**Option A: Install directly**
```bash
pip install requests
```

**Option B: Install from requirements file**
```bash
# Note: The filename is 'requirments.txt'
pip install -r requirments.txt
```

### 3. Run the Script

Launch the application to see the magic happen!

```bash
python3 json_api_fetcher.py
```

## 📦 Managing Dependencies

If you make changes or add new libraries, you can save your environment state:

```bash
# Save current dependencies to 'requirments.txt'
pip3 freeze > requirments.txt
```

---
*Happy Coding!* 🐍
