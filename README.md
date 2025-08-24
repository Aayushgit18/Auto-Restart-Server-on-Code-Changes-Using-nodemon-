# Auto-Restart-Server-on-Code-Changes-Using-nodemon-

**smooth development workflow using Docker** — making **backend (Node.js) changes auto-restart** without needing to restart containers manually.

## 🔁 Auto-Restart Server on Code Changes (Using `nodemon`)

When using a **bind mount** for your project folder (e.g., `-v "$(pwd)":/app`), your **HTML and static files update immediately** on save.
However, **JavaScript code (e.g., `server.js`)** changes **do not trigger a restart** of the Node.js server.

---

### 🔥 Problem

> You edit `server.js`, save the file, refresh the browser — nothing changes, and logs don't update.

This happens because the **Node server was started once** when the container started. It doesn't restart unless:

* You stop and start the container manually (slow)
* OR you rebuild the image (even slower)

---

## ✅ Solution: Use `nodemon` in development

`nodemon` watches file changes and **automatically restarts the Node.js server** — without restarting the container.

---

## 📦 Step-by-Step Setup

### 🛠️ 1. Update `package.json`

Add `nodemon` as a **dev dependency** and create a start script.

```json
{
  "name": "feedback-app",
  "version": "1.0.0",
  "scripts": {
    "start": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "2.0.4"
  }
}
```

---

### 🐳 2. Update `Dockerfile`

Update the `CMD` to use `npm start` instead of `node server.js`.

#### ✅ Updated Dockerfile

```Dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

> `npm start` will use the `"start"` script from `package.json` → which runs `nodemon server.js`

---

### 🔧 3. Rebuild the Image

After updating the Dockerfile, rebuild the image:

```bash
docker build -t feedback-app .
```

---

### 🚀 4. Run Container (with Volumes)

Make sure you include:

* A **named volume** for feedback
* A **bind mount** for live development
* An **anonymous volume** for `node_modules`

```bash
docker run -d -p 3000:80 --name feedback-app \
-v feedback:/app/feedback \
-v "$(pwd)":/app \
-v /app/node_modules \
feedback-app
```

---

## 🧪 Test Live Reload

1. Edit `server.js` and add a log:

```js
console.log(">>> Server running with live reload!");
```

2. Save the file.

3. Submit feedback or trigger a request.

4. Check logs:

```bash
docker logs feedback-app
```

✅ You’ll see the new log — meaning **`nodemon` restarted the server** automatically.

You’ll also see output like:

```
[nodemon] restarting due to changes...
[nodemon] starting `node server.js`
```

---

## 🪟 WSL2 USERS: ⚠️ IMPORTANT NOTE

If you're using **Docker with WSL2 (Windows Subsystem for Linux)**:

> File system events like "file changed" may **NOT be detected correctly** from the Windows side (`C:/`), causing `nodemon` to **not restart**.

### ✅ Fix: Move project into WSL2's native Linux filesystem

Example path:

```
/home/<your-user>/projects/feedback-app
```

### 🧭 How to Access Linux FS in VS Code

1. Open VS Code
2. Install "Remote - WSL" extension
3. Use **WSL terminal**:

   ```bash
   cd /home/<user>/projects
   git clone <your-repo>
   code .
   ```

Now file changes **will be detected** and `nodemon` will restart the server as expected.

---

## 🧠 Recap

| Feature                          | Without `nodemon` | With `nodemon` |
| -------------------------------- | ----------------- | -------------- |
| Auto-restart on JS changes       | ❌ No              | ✅ Yes          |
| HTML changes reflected instantly | ✅ Yes             | ✅ Yes          |
| Needs container restart?         | ✅ Yes             | ❌ No           |
| Needs image rebuild?             | ✅ Sometimes       | ❌ No           |

---

## ✅ Final Development Command

```bash
docker run -d -p 3000:80 --name feedback-app \
-v feedback:/app/feedback \
-v "$(pwd)":/app \
-v /app/node_modules \
feedback-app
``
