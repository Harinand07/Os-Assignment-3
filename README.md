# 📘 Page Replacement Algorithms Simulator

## 📌 Overview

This project implements and analyzes major **page replacement algorithms** used in operating systems. It simulates how pages are loaded into memory and replaced when frames are full.

The algorithms implemented include:

* FIFO (First-In-First-Out)
* LRU (Least Recently Used)
* Optimal
* MRU (Most Recently Used)
* Second Chance (Clock Algorithm)

---

## 🎯 Objectives

* Understand virtual memory and paging
* Implement different page replacement strategies
* Calculate page faults
* Compare algorithm efficiency

---

## 🛠️ Technologies Used

* Python 3.x
* Basic Python libraries
* VS Code / PyCharm / IDLE
* Linux / Ubuntu (optional)

---

## ⚙️ How to Run

1. Clone or download the project
2. Open terminal in project folder
3. Run:

```bash
python main.py
```

4. Enter:

   * Number of frames
   * Page reference string (space-separated)

---

## 📥 Sample Input

```
Frames: 3
Reference String: 7 0 1 2 0 3 0 4 2 3 0 3 2
```

---

## 📤 Sample Output

```
FIFO: 10
LRU: 8
Optimal: 7
MRU: 11
Second Chance: 9
```

---

## 📊 Algorithms Description

### 🔹 FIFO

Replaces the oldest page in memory.

### 🔹 LRU

Replaces the least recently used page.

### 🔹 Optimal

Replaces the page that will not be used for the longest time in future.

### 🔹 MRU

Replaces the most recently used page.

### 🔹 Second Chance

Improved FIFO using reference bits.

---

## 📈 Performance Comparison

* Optimal gives minimum page faults (benchmark)
* LRU performs close to optimal
* FIFO may suffer from Belady’s anomaly
* MRU works only in specific cases
* Second Chance improves FIFO

---

## 🧠 Conclusion

Different algorithms perform differently depending on access patterns. LRU and Optimal generally provide better performance, while FIFO is simpler but less efficient.

---

## 📌 Future Improvements

* GUI visualization
* Graph comparison
* Real-time simulation

---



# Output
<img width="1057" height="685" alt="Screenshot 2026-04-20 115412" src="https://github.com/user-attachments/assets/9dccaf4b-62ef-44ea-8cc7-4330cbf47c59" />
