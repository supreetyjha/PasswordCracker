# 🛡️ Password Cracker (Educational Tool)

A lightweight Python application designed to demonstrate the mechanics of **Brute-Force attacks** and the importance of password complexity. This tool systematically attempts combinations of characters to recover a forgotten password.

## ⚠️ Disclaimer
**This project is for educational and ethical testing purposes only.** Unauthorized access to systems or accounts is illegal. This tool was created to help users understand why long, complex passwords are necessary to stay safe from modern computing power.

## ✨ Features
* **Brute-Force Logic:** Iterates through characters to find the correct match.
* **Custom Character Sets:** Supports lowercase, uppercase, numbers, and symbols.
* **Real-time Feedback:** Shows the number of attempts and the time taken.
* **Complexity Simulation:** Demonstrates how adding just one character exponentially increases the cracking time.

## 🚀 How It Works
The script uses the `itertools` library to generate every possible combination of characters. It starts with 1-character strings and increases in length until it finds a match against the target password.

## 🛠️ How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/supreetyjha/PasswordCracker.git](https://github.com/supreetyjha/PasswordCracker.git)

   Navigate to the folder:

Bash

''cd PasswordCracker''
Run the script:

Bash

''python passwordcracker.py''
📈 Learning Outcomes
Understanding computational complexity (Big O Notation).

Working with Python's itertools and string modules.

Learning the importance of "Salting" and "Hashing" in real-world security (future improvement).

📄 License
This project is licensed under the MIT License.


---

### 3. Pro-Tips for this Project:

1.  **The Disclaimer is Key:** On GitHub, tools like "Password Crackers" can sometimes be flagged if they look malicious. By adding the **"Educational Use Only"** disclaimer clearly at the top, you protect your account and show you are a "White Hat" (ethical) developer.
2.  **Add a `.gitignore`:** If your script generates any log files or uses a virtual environment, make sure your `.gitignore` file includes them to keep the repo clean.
3.  **GitHub Topics:** On your repo page, click the "Settings" gear next to About and add these tags (topics): `python`, `cybersecurity`, `brute-force`, `educational`, `security-tools`. This helps people find your work!

**Since you've now built a Cipher, a Weather App, and a Password Cracker, you're build
