# Python Console Calendar

A lightweight Python script that generates formatted monthly and yearly calendars directly in your terminal using Python's built-in `calendar` module.

## 📁 Project Structure

```text
├── calendar_app.py   # Main Python script
└── README.md         # Project documentation
```

## 🚀 Getting Started

### Prerequisites
* **Python 3.x** installed on your system (no external packages or installations required).

### Installation & Usage
1. Clone or download this repository to your local machine.
2. Open your terminal or command prompt and navigate to the project directory.
3. Run the script:
   ```bash
   python calendar_2027.ipynb
   ```

## 🛠️ Customization
Open `calendar_2027.ipynb` and modify the `year` and `month` variables to display your desired timeframe:

```python
year = 2027
month = 1  # 1 = January, 12 = December
```

To make the week start on **Sunday** instead of the default Monday, add the following line right after `import calendar`:

```python
calendar.setfirstweekday(calendar.SUNDAY)
```

## 📄 License
This project is free to use and modify for personal or educational purposes.
