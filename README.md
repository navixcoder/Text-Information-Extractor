📄 Text Information Extractor

This is a simple Python command-line tool that uses Regular Expressions (Regex) to scan raw text and pull out emails, phone numbers, and dates — then shows them in a neat, structured way. I built this as part of my internship to get comfortable with the re module and text processing.

🔍 What it does

📧 Finds email addresses (works with dots, plus signs, subdomains, etc.)
📱 Extracts phone numbers (international codes, parentheses, dashes, spaces — all good)
📅 Detects dates in different styles (DD/MM/YYYY, MM-DD-YYYY, Jan 5, 2024, and more)
🧹 Optionally cleans or normalises the results using re.sub() if required like hiding phone numbers or nay personal details.
📊 Prints everything in a clear, labelled format

🛠️ The tech behind it

🐍 Python
🧵 The built-in re module — no extra libraries needed, just Python

🗂️ Project structure

```
Text-Information-Extractor/
│── main.py The only script you need
│── sample.txt (optional) some sample text to play with
└── README.md
```

▶️ How to run it

1. Clone the repo or just grab the main.py file.
2. Open your terminal in the project folder.
3. Run the script:

```
python main.py
```

The program will ask you to enter or paste some text. You can also feed it a file directly:

```
python main.py < sample.txt
```

📊 Example

Input text:

```
Contact me at navinya.k@example.com or +91-9876543210.
Meeting on 15/08/2023. Backup: hello+test@domain.co.in
Call (022) 1234-5678 before Jan 5, 2024.
```

Output:

```
📧 Emails Found:
- navinya.k@example.com
- hello+test@domain.co.in

📱 Phone Numbers Found:
- +91-9876543210
- (022) 1234-5678

📅 Dates Found:
- 15/08/2023
- Jan 5, 2024
```

🧠 A closer look at the regex patterns

I kept them readable, well-commented, and reusable inside the script. Here’s exactly what each one does:

📧 Email pattern:
[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}
Breaks down as:
• local part: letters, digits, dots, underscores, percent, plus, hyphens
• @ symbol
• domain part: letters, digits, dots, hyphens
• a dot followed by a TLD of at least 2 letters (like .com, .co.in, .org)
Note: domains with multiple dots (like .co.uk) are caught because the domain part allows additional dots before the final dot.

📱 Phone pattern:
(\+?\d{1,3}[-.\s]?)?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}
This catches:
• optional country code (like +91 or +1) with possible dash, dot, or space
• area code with or without parentheses
• a three-digit group and a four-digit group, separated by dash, dot, or space
It handles formats like +1-555-123-4567, (022) 1234 5678, 9876543210, and more.

📅 Numeric date pattern:
\b\d{1,2}[/-]\d{1,2}[/-]\d{2,4}\b
Finds dates where day and month can be one or two digits, separated by / or -, and year is two or four digits.
The word boundary \b makes sure it doesn’t grab numbers from longer strings. Matches 15/08/2023, 08-15-23, 1/12/99 etc.

📅 Text date pattern:
\b(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]* \d{1,2},? \d{4}\b
Matches a month name (abbreviated or full) followed by day and year. I use re.IGNORECASE in the script so it works with jan, JAN, January, etc.
The optional comma and space mean both “Jan 5, 2024” and “Dec 20 2023” are recognised.

All the extraction uses re.findall() to grab every occurrence. For optional cleaning (like turning phone numbers into digits only or dates into YYYY-MM-DD) I apply re.sub().

🌱 What I learned

This project gave me real, hands-on practice with regular expressions. I now understand how to break down messy, unstructured text and pull out exactly what I need — emails, numbers, dates — without relying on heavy libraries. It also showed me how small, well-crafted patterns can do a lot of heavy lifting in data cleaning.

👨‍💻 Author
Navinya Khandate
Internship Phase 1 – Python Intermediate, Day 5
