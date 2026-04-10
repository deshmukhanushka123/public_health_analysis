# 🩺 Public Health Analytics Dashboard

### Diabetes Risk Prediction using Machine Learning

A simple web-based dashboard that shows patient health data, charts, and predicts whether a person is at risk of diabetes — all running in your browser.

---

## 📌 What Does This Project Do?

This project creates a **web page** (runs in your browser like Chrome) that:

- Shows a table of patient health records (Age, BMI, Blood Pressure, Sugar Level)
- Cleans missing data automatically
- Shows colorful charts — heatmap, histogram, box plot, scatter plot
- Uses a **Machine Learning model** (Logistic Regression) to predict diabetes risk
- Lets you enter your own values (Age, BMI, BP, Sugar) and tells you: **High Risk** or **Low Risk**

> 💡 You do NOT need to know coding to run this. Just follow the steps below carefully.

---

## 🖥️ Requirements

You only need two things installed on your computer:

1. **Python** (a programming language — we'll install it below)
2. **A web browser** (Chrome, Edge, Firefox — you already have one!)

---

## 📥 Step-by-Step Setup Guide (Beginner Friendly)

### ✅ Step 1: Install Python

> If you already have Python installed, skip to Step 2.

1. Open your browser and go to: **https://www.python.org/downloads/**
2. Click the big yellow button that says **"Download Python 3.x.x"**
3. Open the downloaded file to start installation
4. ⚠️ **IMPORTANT:** On the first screen, check the box that says:
   
   ✅ **"Add Python to PATH"**
   
   *(This is very important — do NOT skip this!)*
   
5. Click **"Install Now"** and wait for it to finish
6. Click **"Close"** when done

#### 🔍 How to Check if Python is Installed

1. Press `Windows Key + R` on your keyboard
2. Type `cmd` and press Enter (this opens a black window called Command Prompt)
3. Type the following and press Enter:
   ```
   python --version
   ```
4. You should see something like `Python 3.12.0` — this means Python is installed ✅
5. If you see an error, try reinstalling Python (make sure you check "Add to PATH")

---

### ✅ Step 2: Download This Project

You need to get the project files onto your computer assuming they are not already there.

**Option A — If you received a ZIP file:**
1. Find the ZIP file (probably in your Downloads folder)
2. Right-click on it → Click **"Extract All..."**
3. Choose a location (like your Desktop) and click **"Extract"**
4. You should now have a folder called `public_Health_project` with a file called `app.py` inside

**Option B — If you received a folder:**
1. Simply copy the `public_Health_project` folder to a convenient location (like your Desktop)

---

### ✅ Step 3: Open the Project Folder in Command Prompt

1. Open **File Explorer** and navigate to the `public_Health_project` folder
2. You should see a file called `app.py` inside this folder
3. Click on the **address bar** at the top of File Explorer (where it shows the folder path)
4. Type `cmd` and press **Enter**

   *(This will open a Command Prompt window already pointing to the correct folder)*

   ![Tip: The command prompt should show the path to your project folder]

   You should see something like:
   ```
   C:\Users\YourName\Desktop\public_Health_project>
   ```

---

### ✅ Step 4: Install Required Libraries

In the Command Prompt window (from Step 3), copy and paste the following command, then press **Enter**:

```
pip install streamlit pandas numpy matplotlib scikit-learn
```

**What this does:** It downloads the extra tools that the project needs to run.

⏳ **Wait** for it to finish. You'll see a lot of text scrolling — that's normal!

When it's done, you'll see:
```
Successfully installed ...
```

> ⚠️ **If you get an error like "pip is not recognized":**
> - Try using `pip3` instead of `pip`:
>   ```
>   pip3 install streamlit pandas numpy matplotlib scikit-learn
>   ```
> - If that also doesn't work, Python might not be added to PATH. Reinstall Python and **make sure to check "Add Python to PATH"** (Step 1, point 4).

---

### ✅ Step 5: Run the Project

In the same Command Prompt window, type the following and press **Enter**:

```
streamlit run app.py
```

**What happens next:**

1. You'll see some text in the command prompt including:
   ```
   You can now view your Streamlit app in your browser.

   Local URL: http://localhost:8501
   ```

2. Your **browser will open automatically** with the dashboard! 🎉

3. If the browser does NOT open automatically:
   - Open Chrome (or any browser)
   - Type this in the address bar: **http://localhost:8501**
   - Press Enter

---

### ✅ Step 6: Use the Dashboard

Once the dashboard is open in your browser:

1. **Scroll down** to see all the sections — charts, statistics, data tables
2. At the **bottom of the page**, you'll find the **Patient Risk Prediction** section
3. Enter values for:
   - **Age** (e.g., 45)
   - **BMI** (e.g., 30)
   - **BP** (e.g., 90)
   - **Sugar** (e.g., 150)
4. Click the **"🔍 Predict"** button
5. The app will show:
   - **⚠️ High Diabetes Risk** — if the person is at risk
   - **✅ Low Diabetes Risk** — if the person is safe

---

### 🛑 How to Stop the Project

When you're done using the dashboard:

1. Go back to the **Command Prompt** window (the black window)
2. Press **Ctrl + C** on your keyboard (hold Ctrl and press C)
3. The app will stop, and you can close the window

To run it again later, just repeat **Step 3 and Step 5** (you don't need to install libraries again).

---

## ❓ Troubleshooting (Common Problems & Fixes)

| Problem | Solution |
|---|---|
| `python is not recognized` | Reinstall Python and check ✅ "Add to PATH" |
| `pip is not recognized` | Try `pip3` instead, or reinstall Python with PATH |
| `ModuleNotFoundError: No module named 'streamlit'` | Run: `pip install streamlit` |
| `ModuleNotFoundError: No module named 'sklearn'` | Run: `pip install scikit-learn` |
| Browser doesn't open | Manually go to **http://localhost:8501** |
| Page shows error | Make sure you're in the correct folder (where `app.py` is) |
| Nothing happens after `streamlit run app.py` | Wait 10-15 seconds — it takes a moment to start |

---

## 📁 Project Files

```
public_Health_project/
│
├── app.py       ← The main application (this is the only code file)
└── README.md    ← This instruction file you're reading right now
```

---

## 🔧 Technologies Used

| Technology | What It Does |
|---|---|
| **Python** | The programming language used to write the code |
| **Streamlit** | Turns Python code into a web dashboard (the UI you see) |
| **Pandas** | Handles the patient data (tables, rows, columns) |
| **NumPy** | Performs mathematical calculations |
| **Matplotlib** | Creates the charts (heatmap, histogram, box plot, scatter) |
| **Scikit-learn** | Provides the Machine Learning model for prediction |

---

## 📊 What Data Does It Use?

The app uses a **small built-in sample dataset** of 15 patients with these columns:

| Column | Meaning | Example Value |
|---|---|---|
| Age | Patient's age in years | 45 |
| BMI | Body Mass Index (weight/height measure) | 31 |
| BP | Blood Pressure in mmHg | 90 |
| Sugar | Blood Sugar Level in mg/dL | 150 |
| Outcome | Has diabetes? (0 = No, 1 = Yes) | 1 |

> No external data file is needed — the data is already included in the code.

---

## 📝 Quick Reference Card

```
┌──────────────────────────────────────────────────┐
│          QUICK START (after first setup)          │
│                                                  │
│  1. Open project folder in File Explorer         │
│  2. Click address bar → type "cmd" → Enter       │
│  3. Type: streamlit run app.py                   │
│  4. Dashboard opens in browser automatically     │
│  5. To stop: press Ctrl + C in command prompt    │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## 👤 Author

Developed as part of the **Community Engagement Project (CEP)** coursework — Public Health Analytics.
