# SaveDrops – Blood Donor Management System

SaveDrops is a simple **C++ console-based Blood Donor Management System**. It allows an authorized user to search for donor records by blood group and view donor information stored in text files.

The project demonstrates file handling, functions, conditional statements, loops, string processing, and date calculations in C++.

## Features

- **Login system** to restrict access to the main menu.
- **Blood group search** for all eight common blood groups:
  - A+, A-
  - B+, B-
  - AB+, AB-
  - O+, O-
- **File-based donor records:** donor information is read from a text file matching the selected blood group.
- **Donation validation calculation:** calculates the time elapsed since the date recorded in the donor file.
- **Eligibility status:** displays `Eligible` when more than 120 days have elapsed; otherwise displays `Not Eligible`.
- **Simple menu interface** with an option to exit the program.

## Technologies Used

- **Language:** C++
- **Concepts:** Functions, file handling (`ifstream`), strings, loops, conditional statements, string streams, and date/time handling.
- **Data storage:** Plain-text (`.txt`) files.

## Project Structure

```text
SaveDrops/
│
├── pro.cpp
├── A+.txt
├── A-.txt
├── B+.txt
├── B-.txt
├── AB+.txt
├── AB-.txt
├── O+.txt
├── O-.txt
└── README.md
```

> Create a text file for each blood group using the exact filename shown above. The program looks for the selected blood group's file in its current working directory.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/SaveDrops.git
```

### 2. Open the project directory

```bash
cd SaveDrops
```

### 3. Compile the C++ program

Using g++:

```bash
g++ pro.cpp -o savedrops
```

### 4. Run the program

On Windows:

```bash
savedrops.exe
```

On Linux or macOS:

```bash
./savedrops
```

## How It Works

1. Start the program.
2. Enter the login credentials configured in the source code.
3. Select **Search by Blood Group** from the main menu.
4. Enter a valid blood group, such as `A-` or `O+`.
5. The program opens the matching text file and displays its donor records.
6. For each `Validation` date, it calculates the elapsed time and displays the eligibility status.
7. Select **Exit** to close the program.

## Donor Data Format

Each blood-group text file stores donor records in a simple text format:

```text
Blood group   : A-
Name          : Example Donor
Address       : Example Area
Gender        : Male
Age           : 25
Contact No.   : 01XXXXXXXXX
Validation    : 17.06.2025
```

Use fictional/sample donor details in a public repository. Do not publish anyone's personal information without their explicit permission.

## Important Notes

- The program expects blood-group filenames to match the selected blood group, for example, `A-.txt`.
- The login credentials are currently hardcoded in the source code. This is suitable only for a basic learning demonstration, not a secure authentication system.
- The current eligibility calculation uses a threshold of **more than 120 days** from the recorded validation date.
- The date calculation is a basic implementation and should not be treated as medical advice or confirmation that someone is medically eligible to donate blood. Donor eligibility should be confirmed by qualified healthcare professionals.

## Future Improvements

- Add, update, and delete donor records.
- Add a donor registration system.
- Replace plain-text storage with a database.
- Implement secure authentication.
- Add donor search by location.
- Improve date validation and donor eligibility handling.

## Author

**Your Name**  
C++ Project – SaveDrops

---

If you find this project useful, feel free to ⭐ the repository!
