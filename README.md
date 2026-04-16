
# 🎮 Random Score Game with High Score Tracking

## 📌 Overview

A simple Python-based game that generates a random score for the user and maintains a persistent **high score** using file handling. The application demonstrates core programming concepts such as randomness, file I/O, and basic state persistence.

---

## 🚀 Features

* 🎲 Generates a random score on each run
* 🏆 Tracks and updates the highest score
* 💾 Persistent storage using a local file (`hiscore.txt`)
* ⚡ Lightweight and easy to run

---

## 🛠️ Tech Stack

* **Language:** Python 3
* **Libraries:**

  * `random` (built-in)

---

## 📂 Project Structure

```
project/
│── main.py
│── hiscore.txt
│── README.md
```

---

## ⚙️ How It Works

1. The game generates a random score between 1 and 62.
2. Reads the current high score from `hiscore.txt`.
3. Compares the new score with the stored high score.
4. Updates the file if the new score is higher.

---

## ▶️ Usage

### 🔹 Run the program

```bash
python main.py
```

### 🔹 Output Example

```
You're playing the game
YrScore: 45
```

---

## 📁 File Details

### `hiscore.txt`

* Stores the highest score achieved
* Automatically updated when a new high score is generated

---

## ⚠️ Assumptions

* `hiscore.txt` exists in the same directory
* File contains either an integer or is empty

---

## 🔧 Possible Improvements

* Add user input for player name
* Create a leaderboard system
* Build a GUI using Tkinter or web interface
* Add multiple game rounds
* Implement error handling for file operations

---

## 📚 Concepts Demonstrated

* Random number generation
* File handling (read/write)
* Conditional logic
* Basic state persistence

---

