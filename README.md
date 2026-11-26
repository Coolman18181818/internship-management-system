# ITS — Internship Tracker System

A Windows desktop application that manages a university internship programme end to end: companies post jobs, students apply, HR staff review applications, supervisors track logbooks and evaluate interns, and administrators manage everything.

Built with **C# Windows Forms** (.NET Framework 4.8) and **SQL Server**. Group assignment for the **Object-Oriented Programming (OOP)** module, Asia Pacific University — Group 10.

![Login form](docs/screenshot-login.png)

## Roles and features

| Role | Can do |
|---|---|
| **Admin** | Create and manage users, companies, jobs and supervisor assignments |
| **Student** | Browse open jobs, apply, respond to offers, write weekly logbooks, view evaluations |
| **HR** (company) | Post jobs, review applications, send offers |
| **Supervisor** | View assigned interns, read logbooks, submit evaluations and marks |

Also includes SHA-256 password hashing, email validation and a repository layer (`Repositories/`) that keeps all SQL in one place with parameterised queries.

## Tech

C# · Windows Forms · .NET Framework 4.8 · SQL Server (LocalDB) · ADO.NET

## Run it

1. Install **Visual Studio 2022** with the *.NET desktop development* workload (this includes SQL Server LocalDB).
2. Create the database — open a terminal and run:

   ```bash
   sqlcmd -S "(LocalDB)\MSSQLLocalDB" -Q "CREATE DATABASE OOPGroup10"
   sqlcmd -S "(LocalDB)\MSSQLLocalDB" -d OOPGroup10 -i OOP_Assignment_G10/SQLQuery.sql
   ```

   (Or open `SQLQuery.sql` in Visual Studio's SQL Server Object Explorer and run it against a new `OOPGroup10` database.)
3. Open `OOP_Assignment_G10.sln` and press **F5**.

### Demo accounts

All demo accounts use the password `abc123`.

| Role | Email |
|---|---|
| Admin | Admin@gmail.com |
| HR | HR@gmail.com |
| Supervisor | Ramli@gmail.com |
| Student | Sam@gmail.com |

## My contributions

I built the **Supervisor module** (`Lee_SPV/` — the supervisor dashboard, intern list, intern information changes and evaluation screens) and worked on the **Student form** UI.

## Team

- Yap Hao Yu — [@Yuyu9487](https://github.com/Yuyu9487)
- Kaw Wen Xuan — Ayatsuki
- Yeap Zheng Hui
- Me — [@Coolman18181818](https://github.com/Coolman18181818)

The full commit history from the original team repository is preserved.
