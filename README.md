# Portfolio management system

Two related projects about keeping track of investments.

**The web app** (`Web_Portfolio_Management/`) is PHP and MySQL. You log in, add stocks to a portfolio or a watchlist, and record what you buy and sell.

**The data system** (`Integrated_Financial_Data_System/`) is a larger database design for users, investments, market prices and alerts. A Python script fills it from a file with 13,750 rows of simulated prices.

![How the web app tables connect](Web_Portfolio_Management/Portfolio_Management_ER%20Diagram.png)

## Run the web app

1. Create a MySQL database and run `PORTFOLIO_MANAGEMENT_SYSTEM.sql`.
2. Put the folder in a local PHP server such as XAMPP.
3. Set your database login in `config.php` and `connection.php`.

## Run the data system

Run `FMPS_Master_Full_Setup.sql`, then `FMPS_Master_Python_Loader.py` with your own login.

It's a class project meant for your own computer. Don't put it on the open web without adding proper security.
