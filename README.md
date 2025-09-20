# Tech Knowledge Hub

A lightweight **offline-ready knowledge hub** for quick reference on topics like Linux, Docker, Kubernetes, Jenkins, and AWS.  
Built with **HTML, CSS, and JavaScript**, and served via a simple Node.js/Express server.

---

## 🚀 Features
- Sidebar navigation with quick search
- Organized content sections (Linux, Docker, Kubernetes, Jenkins, AWS)
- Responsive layout with modern UI
- Externalized **CSS** and **JavaScript**
- Ready to run inside **Docker**

---

## 📂 Project Structure

```
projects/tech-knowledge-hub
├── Dockerfile          # Docker setup for containerized deployment
├── package.json        # Node.js dependencies
├── server.js           # Express server entry point
├── public/             # Static assets
│   ├── css/
│   │   └── styles.css  # Main stylesheet
│   └── js/
│       └── script.js   # Frontend JavaScript
└── views/
    └── index.html      # Main application page
```

---

## 🛠️ Setup & Usage

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Locally
```bash
node server.js
```

Visit: [http://localhost:3000](http://localhost:3000)

### 3. Run with Docker
```bash
docker build -t tech-knowledge-hub .
docker run -p 3000:3000 tech-knowledge-hub
```

---

## 📖 Topics Covered
- 🐧 **Linux** — commands, system administration, and best practices  
- 🐳 **Docker** — containerization and orchestration basics  
- ⚓ **Kubernetes** — cluster management and YAML configurations  
- 🤖 **Jenkins** — CI/CD pipelines and automation  
- ☁️ **AWS** — cloud services and use cases  

---

## 👤 Author
**Soliman Ali**
