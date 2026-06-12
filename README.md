# PROG5121 Part 3 Project

Student: Shaun Rikhotso
Course: PROG5121 Programming 1A
Institution: Rosebank International

## 📘 Overview
This project is the implementation of **Part 3 — Store Data and Display Task Report** for the PROG5121 Programming assignment.  
It is written in **Java** and designed to run in **Apache NetBeans**.  

The program simulates a messaging system where messages can be:
- Sent
- Disregarded
- Stored  

It also provides a **menu system** for interacting with stored messages and includes **JUnit tests** to validate functionality.

---

## 🛠 Features
- **Message Categorization**
  - Sent Messages
  - Disregarded Messages
  - Stored Messages
- **Stored Messages Menu**
  - Display sender & recipient
  - Display longest stored message
  - Search by message ID
  - Search by recipient
  - Delete by hash
  - Display full report
- **Unit Testing**
  - Verifies arrays are correctly populated
  - Confirms longest stored message
  - Validates searching and deletion

---

## 📂 Project Structure

---

## ▶️ How to Run
1. Open **Apache NetBeans**.
2. Create a new **Java Application project**.
3. Add the files:
   - `Message.java` under **Source Packages**.
   - `PROG5121Part3.java` under **Source Packages**.
   - `PROG5121Part3Test.java` under **Test Packages**.
4. Run `PROG5121Part3.java` to start the program.
5. Use the menu options to interact with messages.

---

## ✅ Running Tests
1. Ensure **JUnit 5** is added to your project:
   - Right‑click project → **Properties** → **Libraries** → **Add Library** → select **JUnit**.
2. Place `PROG5121Part3Test.java` under **Test Packages**.
3. Right‑click the test file → **Run File**.
4. NetBeans will show green checkmarks if all tests pass.

---

## 📌 Example Test Data
The program uses hard‑coded test data for simplicity:
- `Did you get the cake?` → Sent  
- `Where are you? You are late! I have asked you to be on time.` → Stored  
- `Yohoooo, I am at your gate.` → Disregard  
- `It is dinner time!` → Sent  
- `Ok, I am leaving without you.` → Stored  

---


