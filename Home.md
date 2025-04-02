Welcome to the SP3 wiki!

**UC1: StartMenu**

System loads accounts/accounts data.
System ask whether you have an account or create one.

Rainy Day:

If user tries login, with no known accounts, they will be asked to create one.
Incorrect User information typed: Username/Password.
***
**UC1.5: Select User**

System loads available users/options to create new user on account
default: 1 user, 1 Kids account.

Rainy day:

User types incorrect, catches error ask recursively.
***
**UC2: Main Menu**

System loads User data: Watchlist & Watchedlists, and Selection of Media: Movies/Series

Show User options: 
- Search Category/ Specific movies.
- Watchlist
- Watched List
- Change User
- Logout

Rainy Day:

What happens if user types incorrect option.
Missing data in lists / WatchedList.

***
**UC3: User Selection of Media if Category was chosen.**

User picks Genre, then gets selection of movies/series in selected Genre.

Rainy Day:

What happens if user types incorrect option.

***
**UC4: User Selection of Media if Watched/WatchList was chosen.**

Shows list.

Rainy Day:

What happens if one or both is empty? return to main menu.

***
**UC5: Change user:**

Returns to Select user.

***
**UC6: Logout.**

Systems saves User data. and ends session.

