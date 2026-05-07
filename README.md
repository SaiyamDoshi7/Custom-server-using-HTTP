# 🚀 Custom Node.js HTTP Server

This project is a simple custom HTTP server built using Node.js core modules without using Express.js.  
It serves multiple HTML pages based on different routes and also handles invalid routes with a custom 404 page.

---

# ✨ Features

- 🌐 Create server using Node.js
- 🛣️ Routing without Express.js
- 📄 Serve multiple HTML pages
- ❌ Custom 404 error page
- ⚡ Uses Node.js core modules only
- 🎯 Beginner friendly project

---

# 🛠️ Technologies Used

- 🟢 Node.js
- 📜 JavaScript
- 🌍 HTML

---

# 📦 Modules Used

## 🌐 HTTP Module

Used to create the server.

```js
const http = require("http");
```

## 📂 File System Module

Used to read HTML files.

```js
const fs = require("fs");
```

## 🛤️ Path Module

Used to handle file paths.

```js
const path = require("path");
```

---

# 📁 Project Structure

```bash
project-folder/
│
├── server.js
│
├── pages/
│   ├── index.html
│   ├── about.html
│   ├── service.html
│   ├── contact.html
│   └── 404.html
│
└── README.md
```

---

# ⚙️ How It Works

The server checks the requested URL using `req.url`.

According to the route, it loads the correct HTML page.

## 🔗 Example Routes

| Route | Page |
|------|------|
| / | index.html |
| /about | about.html |
| /service | service.html |
| /contact | contact.html |
| Invalid Route | 404.html |

---

# 📥 Installation

## 1️⃣ Install Node.js

Download Node.js from the official website:

https://nodejs.org

---

## 2️⃣ Open Project Folder

Open terminal inside the project folder.

---

## 3️⃣ Run Server

```bash
node server.js
```

---

# ▶️ Server Output

After running the server:

```bash
Server running on 8000
```

---

# 🌍 Open In Browser

## 🏠 Home Page

```txt
http://localhost:8000/
```

## ℹ️ About Page

```txt
http://localhost:8000/about
```

## 🛠️ Service Page

```txt
http://localhost:8000/service
```

## 📞 Contact Page

```txt
http://localhost:8000/contact
```

---

# ❗ Error Handling

- 🚫 If page is not found, `404.html` is displayed.
- ⚠️ If server cannot read the file, it returns:

```txt
Internal Server Error
```

---

# 📚 Concepts Learned

This project helps in understanding:

- 🟢 Node.js basics
- 🌐 Creating HTTP server
- 🛣️ Routing
- 📂 File handling
- 🔄 Request and response cycle
- 📡 Status codes
- 💻 Backend fundamentals

---

# 👨‍💻 Author

Developed for learning Node.js custom server and routing concepts.
