Project Title

Password Strength Analyzer

Internship

Thiranex Cybersecurity Internship

1. Introduction

Password security is an important part of cybersecurity. Weak passwords can be easily guessed or compromised, which may allow unauthorized users to access accounts and sensitive information.

The Password Strength Analyzer is a Python-based cybersecurity project that evaluates the strength of a password based on several security criteria and provides feedback to the user.

2. Objectives
Analyze the strength of a password.
Check password length.
Identify uppercase and lowercase characters.
Check for numbers.
Check for special characters.
Classify passwords based on strength.
Provide suggestions for creating stronger passwords.
Promote good password-security practices.
3. Features

The analyzer checks:

Feature	Requirement
Length	At least 8 characters
Uppercase	At least one A-Z
Lowercase	At least one a-z
Number	At least one 0-9
Special Character	At least one symbol

The password receives a score from 0 to 5.

Strength Levels
0–1: Very Weak
2: Weak
3: Medium
4: Strong
5: Very Strong
4. Technologies Used
Python 3
Regular Expressions (re)
VS Code / PyCharm / IDLE
Command Prompt or Terminal
5. Project Structure
Password-Strength-Analyzer/
│
├── password_analyzer.py
├── README.md
└── screenshots/
    └── output.png
6. How It Works
User enters password
        ↓
Check password length
        ↓
Check uppercase letters
        ↓
Check lowercase letters
        ↓
Check numbers
        ↓
Check special characters
        ↓
Calculate score
        ↓
Determine password strength
        ↓
Display result and suggestions
7. Example

Input:

Hello@123

Analysis:

Length:          ✓
Uppercase:       ✓
Lowercase:       ✓
Number:          ✓
Special Character: ✓

Result:

Password Strength: Very Strong
Score: 5/5
8. Installation

Install Python 3 from the official Python website:

Python.org

Clone or download the project, then run:

python password_analyzer.py

No external Python packages are required for the basic version.

9. Security Recommendations

A strong password should generally:

Be long and unique.
Avoid names, birthdays, phone numbers, and common words.
Avoid reusing the same password across different accounts.
Use a password manager when appropriate.
Use multi-factor authentication (MFA) where available.
Never share passwords with others.
10. Limitations

This project uses basic password characteristics to estimate strength. A password can satisfy all five checks and still be predictable—for example, a commonly used password with a number and symbol added.

Therefore, this analyzer should be considered an educational cybersecurity project, not a complete password-security solution.

11. Future Enhancements

Future versions could include:

Password entropy calculation.
Detection of common and compromised passwords.
Password-strength visualization.
GUI using Tkinter.
Web-based interface.
Real-time password feedback.
Integration with secure registration systems.
12. Conclusion

The Password Strength Analyzer demonstrates fundamental cybersecurity concepts through Python programming. It helps users understand what makes a password stronger and encourages safer password practices.

Developed as part of the Thiranex Cybersecurity Internship.
