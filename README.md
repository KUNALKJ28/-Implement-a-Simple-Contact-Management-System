# Implement a Simple Contact Management System

A simple Python command-line application to **add, view, edit, and delete contacts**.  
Each contact contains a **name**, **phone number**, and **email address**.

**Task:** 3 – Implement a Simple Contact Management System  
**Author:** Kunal

---

## 📁 Project Files

- `app.py` – Main Python script containing the contact management logic. :contentReference[oaicite:1]{index=1}  
- `contacts.json` – Example data file showing how a contact can be stored. :contentReference[oaicite:2]{index=2}  
- `README.md` – Project documentation.

> Note: Current version stores contacts in memory using a Python dictionary.

---

## ⚙️ Features

1. **Add Contact**  
   - Enter name, phone, and email.  
   - Contact is stored in a dictionary.

2. **View Contacts**  
   - Lists all saved contacts in the format:  
     `Name: <name>, Phone: <phone>, Email: <email>`

3. **Edit Contact**  
   - Search by contact name.  
   - Update phone and email for that contact.

4. **Delete Contact**  
   - Remove a contact by name.

5. **Exit**  
   - Quit the program safely.

---

## 🚀 How to Run

1. Terminal / PowerShell open karo.
2. Project folder me jao:



Program run
python app.py
(OR)
python3 app.py


🧪 Sample Console Output

Contact Management System
1. Add Contact
2. View Contacts
3. Edit Contact
4. Delete Contact
5. Exit
Choose an option: 1
Enter name: kunal
Enter phone number: 1234567
Enter email: xyz@gmail.com
Contact kunal added.

Contact Management System
1. Add Contact
2. View Contacts
3. Edit Contact
4. Delete Contact
5. Exit
Choose an option: 2
Name: kunal, Phone: 1234567, Email: xyz@gmail.com


🔍 Internal Logic (Short Overview)

Contacts stored in a dictionary:

contacts = {
    "kunal": {"phone": "1234567", "email": "xyz@gmail.com"}
}

Functions:

add_contact() – adds a new contact

view_contacts() – prints all contacts

edit_contact() – updates an existing contact

delete_contact() – removes a contact

main() function continuously shows menu and calls above functions based on user choice. 

app


💡 Possible Improvements

Save contacts to a JSON file (contacts.json) automatically. 

contacts

Input validation (phone/email format check).

Search contacts by partial name.

Add GUI using Tkinter or a web interface (Flask/Django).
   ```bash
   cd "Task 3"
