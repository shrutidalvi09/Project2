📧 Smart Email Assistant
AI-powered email reply generator using Spring Boot, React, and Google Gemini API
The Smart Email Assistant generates context-aware, tone-specific email replies based on user-provided content. It streamlines communication, boosts productivity, and integrates seamlessly with Gmail through a custom browser extension.

---

🚀 Features
**AI-Generated Email Replies** using Google Gemini
**Tone Selection:** professional, friendly, casual
**Responsive UI** built with React + Material UI
**Copy to Clipboard** option for generated messages
**Chrome Extension Integration** — adds an “AI Reply” button inside Gmail
**Secure API Handling** using environment variables
**Fast REST API** built with Spring Boot and WebClient

---

🛠️ Tech Stack

### Backend
1.Spring Boot
2.Java
3.WebClient (non-blocking HTTP)
4.Gemini API

### Frontend
1.React
2.Material UI
3.Axios

### Browser Extension
1.Manifest v3
2.Content Script injection
3.Gmail toolbar integration

---

## 📦 Project Structure

```
/backend
  ├── EmailGeneratorController.java
  ├── EmailGeneratorService.java
  ├── EmailRequest.java
  └── application.properties

/frontend
  ├── App.jsx
  ├── components
  └── styles

/extension
  ├── manifest.json
  ├── content-script.js
  └── icons/
```

---

⚙️ How It Works
1. User enters the original email content and selects a tone.
2. React frontend sends a POST request to `/api/email/generate`.
3. Spring Boot backend constructs an AI prompt and sends it to Gemini.
4. Gemini generates a reply using NLP.
5. The reply is returned to the frontend or auto-inserted into Gmail via the extension.

---

🧪 Testing
* **Postman** for API calls
* **JUnit + Mockito** for backend unit tests
* **React Testing Library** for component testing
* **Manual Gmail testing** for the Chrome extension

---

🔐 Security
* API keys stored in environment variables
* CORS enabled for frontend communication
* Sanitized inputs before processing
* HTTPS recommended for production deployments

---

🚧 Limitations
* No multi-language support (English only)
* No direct email sending or inbox integration
* Limited tone styles
* Requires internet to access Gemini API

---

🔮 Future Enhancements
* Multi-language support
* Direct Gmail/Outlook integration
* Advanced tones (empathetic, concise, persuasive)
* User login & reply history
* Offline draft generation
* Context-aware multi-turn conversation memory

---

▶️ Running the Project

### Backend (Spring Boot)
```bash
cd backend
./mvnw spring-boot:run
```

### Frontend (React)
```bash
cd frontend
npm install
npm start
```

### Chrome Extension
1. Go to `chrome://extensions/`
2. Enable **Developer Mode**
3. Click **Load Unpacked**
4. Select the `extension/` folder

---

## 📄 License
This project is for educational and research purposes.

---
