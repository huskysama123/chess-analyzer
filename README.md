# ♟ Chess Analyzer Web App

A web-based chess analysis tool using Stockfish engine.

## 📌 Project Goal

Build a serious engineering-style web application that:
- Displays interactive chess board
- Imports PGN
- Connects to Stockfish engine
- Analyzes moves and evaluations
- Shows blunders / inaccuracies

This project follows a clean workflow:
Design → Structure → Clean Code → Git Workflow → Refactor → Deploy

---

## 🚀 Tech Stack

- HTML5
- CSS3 (BEM + variables)
- Vanilla JavaScript (ES6+)
- Stockfish (WASM)
- Git & GitHub

Future:
- NodeJS backend
- Database
- API integration

---

## 📁 Folder Structure
assets/
css/
js/
images/
docs/


---

## ⚙ Features (Planned)

- [ ] Chess board rendering
- [ ] PGN upload
- [ ] Engine evaluation
- [ ] Move classification
- [ ] Analysis dashboard
- [ ] Game history

---

## 🧠 Architecture

Frontend-only SPA structure.

Modules:
- board.js → board rendering
- engine.js → Stockfish communication
- api.js → external API calls
- app.js → main controller

---

## 📈 Development Roadmap

### Phase 1 – Frontend Foundation
- HTML semantic layout
- CSS architecture
- JS modular structure

### Phase 2 – Chess Engine
- Integrate Stockfish
- Connect via Web Worker
- Parse evaluation

### Phase 3 – UI Improvements
- Evaluation bar
- Move classification
- Mistake detection

---

## 🧑‍💻 Author

Duy – Software Engineering student  
FPT University  

---

## 📄 License

MIT License

