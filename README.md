# Eye Disease Diagnosis System

A rule-based system that suggests an eye disease diagnosis from selected symptoms.

## Features

- Users answer the symptom questions and get a result with advice
- Saved reports for each user
- Admins add diagnosis rules, results and advice
- Admins view users and all reports

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/eye_disease_diagnosis.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`.
4. Create a MySQL database named `eye` and import `sql/eye.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/eye_disease_diagnosis/`.

## Database tables

`diagnosis`, `login`, `report`, `state`, `symptoms`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |

## Notes

- The system looks for an exact match between the answers and a rule in the `diagnosis` table.
- This is an educational project. It is not medical advice and must not replace a health professional.
