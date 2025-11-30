# Python Backend Server for Complaints App  

This is a **Flask-based Python backend server** that provides APIs for the **Complaints application**, including:  

- **Chatbot functionality** using Google's Gemini API  
- **Analytics generation** with Matplotlib and NumPy  
- **Data visualization and processing**  

---

## 📌 Prerequisites  

### ✅ Install Python  
Ensure you have **Python 3.10** installed **for this project only**, while keeping **Python 3.12 as the permanent version** for other projects.  

To check the installed Python version:  
```bash
python --version
```
or  
```bash
python3 --version
```
If Python 3.10 is not installed, download it from [Python's official website](https://www.python.org/downloads/release/python-3100/).
don't add the path to environment variables  

---

## 🚀 Front End Setup Instructions  
### 1️⃣ Run the Frontend
run following commands :

npm i
npm run dev

The server will start on: **http://localhost:5000** 
## 🚀 Back End Setup Instructions  

### 1️⃣ Create a Virtual Environment  
Open new terminal and Navigate to the `python_server` directory and run:  
Using Python 3.10 explicitly:  
```bash
py -3.10 -m venv venv
```

---

### 2️⃣ Activate the Virtual Environment  
Run the following command based on your OS:  

#### 🖥️ Windows:  
```bash
venv\Scripts\activate
```
#### 🐧 macOS/Linux:  
```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies  
Inside the virtual environment, install required packages:  
```bash
pip install -r requirements.txt
```

---

### 4️⃣ Set Environment Variables  
Create a `.env` file in the `python_server` directory and add:  
```
GEMINI_API_KEY=your_api_key_here
```

Alternatively, manually set it:  

#### 🖥️ Windows (PowerShell):  
```powershell
$env:GEMINI_API_KEY="your_api_key_here"
```
#### 🐧 macOS/Linux:  
```bash
export GEMINI_API_KEY="your_api_key_here"
```

---

### 5️⃣ Run the Flask Server  
Once everything is set up, start the server using:  
```bash
python app.py
``` 

---

## 📡 Available Endpoints  

| Endpoint               | Method | Description |
|------------------------|--------|-------------|
| `/chatbot`            | `POST` | Chatbot functionality using Gemini API |
| `/generate_analytics` | `POST` | Generates analytics charts |

---

## 🔗 Connecting to Supabase Edge Functions  

To integrate the **Python backend with Supabase Edge Functions**, configure the `FLASK_SERVER_URL` secret in your Supabase project.  

For local development, use:  
- **http://localhost:5000** (if running Flask locally)  
- **Public URL** (if using ngrok to expose the local server)  

---

## ⚠️ Troubleshooting  

**1️⃣ Flask Module Not Found?**  
Ensure the virtual environment is activated before running `app.py`:  
```bash
venv\Scripts\activate   # Windows  
source venv/bin/activate  # macOS/Linux
```

**2️⃣ Issues with `pip install`?**  
Try upgrading `pip` and `setuptools`:  
```bash
pip install --upgrade pip setuptools
```

**3️⃣ Need Python 3.10 for This Project but 3.12 for Others?**  
Set Python 3.10 for this virtual environment only:  
```bash
python3.10 -m venv venv
```
For your **default system Python**, keep 3.12 installed.  

---

## 🛠️ Additional Notes  

- Always activate the virtual environment before running the backend.  
- If deploying online, update `FLASK_SERVER_URL` accordingly.  

---

This should provide **a complete and structured guide** for setting up and running the backend! 🚀