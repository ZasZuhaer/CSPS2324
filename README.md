<div align="center">

# 🤝 Dalali

**A desktop marketplace where clients post tasks and brokers get them done.**

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-0078D4?style=for-the-badge)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)

</div>

*Dalali* means brokerage. This Windows desktop app connects clients who need something done, such as government aid paperwork at an office, with brokers who take the work on. Built as the C# project for the Spring 2023-24 semester.

## ✨ Features

- 🔐 **Sign up and log in** as a client or a broker, with password rules (a capital letter and a number) and a forgotten-password option
- 📝 **Clients request tasks**: task name, type, office, description, bid price and completion time
- 📋 **Task board**: pending, ongoing and completed tasks, with search and filters
- 🧑‍💼 **Brokers**: broker details and ratings that clients can check
- 💰 **Wallet**: balance, deposits and withdrawals using a transaction ID, network and wallet address
- 🛡️ **Admin control**: view users and tasks in grids and delete selected entries
- ⚙️ **Account settings** for clients and brokers

## 🛠️ Built with

- C# and Windows Forms on .NET Framework
- SQL Server LocalDB through ADO.NET (`SqlConnection`)

## 🚀 Run it

1. Open `Main/CSPS2324/CSPS2324.sln` in **Visual Studio**.
2. Check the database connection string in `Main/HomePage/App.config`. It points at SQL Server LocalDB.
3. Set **HomePage** as the start-up project and press **F5**.

## 🗂️ Project structure

```
Main/
  HomePage/   forms: login and sign-up, tasks, admin control, account settings, task box control
              ServerFunctions.cs holds all database queries
  CSPS2324/   solution and launcher
  Images/     app artwork and icon
```
