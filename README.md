# AI-Powered-Personal-Finance-Manager



**An intelligent expense tracker and budgeting tool built in Java** that not only records your expenses but also learns from your spending patterns to give smart money-saving suggestions.
With **real-time charts**, **AI predictions**, and **OCR-based bill scanning**, it’s your personal financial advisor in one app.

---

## 🚀 Features

* **📊 Track & Manage Expenses**
  Record daily expenses with categories, amounts, and payment methods.

* **🎯 Set Budget Goals**
  Define monthly/weekly budgets and monitor progress.

* **🤖 AI-Based Savings Suggestions** *(via Weka/DL4J)*
  Get personalized financial tips based on your spending habits.

* **📈 Dynamic Charts & Reports** *(JavaFX)*
  Visualize spending trends and compare categories.

* **🧾 OCR Bill/Receipt Scanning** *(Tesseract OCR integration)*
  Automatically extract details from bills and receipts.

* **💾 Offline & Online Data Storage**
  Store locally in SQLite or sync with MySQL.

---

## 🛠️ Tech Stack

| Component            | Technology            |
| -------------------- | --------------------- |
| **Frontend (UI)**    | JavaFX / Swing        |
| **Backend Logic**    | Java 17+              |
| **Database**         | SQLite / MySQL        |
| **Machine Learning** | Weka / Deeplearning4j |
| **OCR**              | Tesseract OCR         |
| **Charts & Graphs**  | JavaFX Charts API     |

---

## 📂 Project Structure

```
📦 AI-Personal-Finance-Manager
 ┣ 📂 src
 ┃ ┣ 📂 ui           # JavaFX UI components
 ┃ ┣ 📂 ml           # Machine learning models
 ┃ ┣ 📂 ocr          # Bill scanning & OCR logic
 ┃ ┣ 📂 db           # Database connection & queries
 ┃ ┗ 📂 utils        # Helper functions
 ┣ 📂 resources      # Images, icons, FXML files
 ┣ 📜 pom.xml        # Maven dependencies
 ┗ 📜 README.md
```

---

## 📸 Screenshots

*(Add your app screenshots here for better appeal)*

---

## ⚙️ Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/AI-Personal-Finance-Manager.git
   cd AI-Personal-Finance-Manager
   ```

2. **Install dependencies** (via Maven)

   ```bash
   mvn clean install
   ```

3. **Run the app**

   ```bash
   mvn javafx:run
   ```

4. *(Optional)* Install **Tesseract OCR** and configure its path in `ocr/config.properties`.

---

## 🧠 AI Model Details

* Uses **Weka/Deeplearning4j** to analyze historical expense data.
* Predicts overspending risks and suggests optimal budget allocation.
* Trains incrementally as more user data is entered.

---

## 🏆 Why This Project Stands Out

* **Combines Finance + AI + OCR in Java** — rare in typical student projects.
* **Visually impressive** with interactive charts.
* **Real-world use case** recruiters can relate to.

---

## 🤝 Contributing

Contributions are welcome! Please fork the repo, make changes, and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

