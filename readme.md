# Apex Digital Bank

A full-featured desktop **banking management system** built with **Python** and **ttkbootstrap**, developed as a Software Engineering course project. Beyond core banking workflows, the project demonstrates **Cyclomatic Complexity-driven testing**, **White-Box & Black-Box verification**, local data persistence, and a local **Ollama AI assistant (Arna AI)**.

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3670A0?style=flat-square&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/GUI-ttkbootstrap-2B5B84?style=flat-square" alt="ttkbootstrap" />
  <img src="https://img.shields.io/badge/AI-Ollama%20(llama3.2)-000000?style=flat-square" alt="Ollama" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

---

## Highlights & Engineering Focus

- **Modern Desktop Banking UI:** Built using Python and the `ttkbootstrap` GUI framework.
- **Complexity-Driven Design:** Key transaction functions (such as *Send Money* and *Approve Request*) were intentionally designed around target **Cyclomatic Complexity (CC)** scores so every decision path can be systematically tested.
- **White-Box & Black-Box Testing:** Internal logic paths and external user-facing requirements were verified end-to-end.
- **Local Data Persistence:** Stores accounts, requests, and transaction audit history in local JSON and log files (`users.json`, `pending_requests.json`, `transactions.log`).
- **Arna AI Assistant (Ollama):** Integrated local LLM assistant powered by Ollama (`llama3.2`) for banking queries and general financial questions using account data.

---

## Getting Started

### Prerequisites
- Python 3.8+
- [Ollama](https://ollama.com/) (required for the Arna AI assistant feature)

### 1. Install Python Dependencies

```bash
git clone https://github.com/KuroiAkuma19/Apex-Digital-Bank.git
cd Apex-Digital-Bank

pip install ttkbootstrap requests
```

### 2. Set Up Ollama (Arna AI)

```bash
ollama pull llama3.2
```

Ensure the Ollama service is running in the background before launching `main.py`.

### 3. Run the Application

```bash
python main.py
```

---

## Test Accounts

| Username | Transaction PIN |
| :--- | :--- |
| `Lance` | `2903` |
| `Shervin` | `2805` |

### Key Testing Scenarios

1. **Validate an Approved Request:** Log in as `Lance` and inspect the transaction history. The `$1,000.00` request from `Shervin` should appear as `Receive (Request)` with status `Success`.
2. **Verify Denied Request Filtering:** Log in as `Shervin`. The `$2,000.00` request from `Lance` should not appear on the dashboard, confirming `denied` entries in `pending_requests.json` are filtered out.
3. **Test Arna AI Assistant:** Open the AI Assistant and ask for your *"last transactions"* or *"balance"* to verify internal account data retrieval via Ollama.

---

## Project Structure

```text
Apex-Digital-Bank/
├── main.py                 # Main GUI, banking logic & Arna AI integration
├── users.json              # Local user account store
├── pending_requests.json   # Pending, approved, and denied money requests
├── transactions.log        # Transaction audit log
└── LICENSE                 # MIT License
```

> **Tip:** Consider renaming the existing `readme.txt` to `README.md` in the repository so GitHub renders this documentation automatically on the project page.

---

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))
