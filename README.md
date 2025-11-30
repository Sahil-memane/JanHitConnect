# 🏛️ JanHitConnect – Public Grievance & Resource Analytics Platform

JanHitConnect is a digital platform designed to help citizens submit public grievances and allow authorities to view analytics, manage issues, and predict future resource requirements.  
The system combines a modern UI, real-time data, and AI-powered analytics for smarter civic management.

---

## 🚀 Features

### ⭐ Citizen Features
- Submit complaints with text, images, and location  
- Track grievance status  
- View previously submitted complaints  

### ⭐ Admin / Authority Features
- Manage and categorize complaints  
- Dashboard for insights  
- Visualization of trends  
- Analytics for resource usage (water/energy)  
- AI-based future consumption prediction  

### ⭐ Additional Highlights
- Fast, modern UI built using Vite + React  
- Secure backend with Flask  
- Supabase integration for database and authentication  
- Lightweight, modular, and scalable architecture  

---

## 🧠 Tech Stack

### **Frontend**
- Vite  
- React (TypeScript)  
- Tailwind CSS  
- ShadCN UI Components  

### **Backend**
- Python Flask  
- JWT Authentication  
- Supabase (Database + Storage)  

### **AI & Data Analytics**
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib (optional visualizations)  

### **Deployment**
- Vercel (Frontend)  
- Docker / Railway / Render (Backend)  
- Supabase Hosting (DB + Storage)  

---

## 📁 Project Structure

```
JanHitConnect/
│── public/                  # Static assets (icons, images)
│── src/                     # Frontend React source code
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── App.tsx
│
│── python_server/           # Flask backend API
│   ├── app.py
│   ├── routes/
│   ├── models/
│   └── utils/
│
│── supabase/                # Supabase configuration
│── package.json
│── vite.config.ts
│── tailwind.config.ts
│── README.md
```

---

## ⚙️ Installation & Setup

### **1️⃣ Clone the Repository**
```sh
git clone https://github.com/YOUR-USERNAME/JanHitConnect.git
cd JanHitConnect
```

---

## **2️⃣ Install Frontend**

Install dependencies:
```sh
npm install
```

Run development server:
```sh
npm run dev
```

Frontend runs at:  
➡ **http://localhost:5173**

---

## **3️⃣ Install & Run Backend (Flask)**

Navigate to backend folder:
```sh
cd python_server
```

Install dependencies:
```sh
pip install -r requirements.txt
```

Run backend server:
```sh
python app.py
```

Backend runs at:  
➡ **http://localhost:5000**

---

## 🔐 Environment Variables

Create `.env` files in both **frontend** and **backend**.

### **Frontend `.env`**
```
VITE_SUPABASE_URL=
VITE_SUPABASE_KEY=
VITE_API_BASE=http://localhost:5000
```

### **Backend `.env`**
```
SUPABASE_URL=
SUPABASE_KEY=
JWT_SECRET=
```

---

## 🛠️ Build for Production

### **Frontend Build**
```sh
npm run build
```

### **Backend Build (Docker Example)**
```sh
docker build -t janhitconnect-backend .
docker run -p 5000:5000 janhitconnect-backend
```

---

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!  
Feel free to open an issue or submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 🙌 Credits

- React + Vite Community  
- Python Flask Contributors  
- Supabase Team  
- Dataset Providers  
- All Contributors to **JanHitConnect**
