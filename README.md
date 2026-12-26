# ATM Management System

A Java Swing desktop project that models account registration and ATM transactions with MySQL. Use a local test database and fictional account details.

## Open the project


```sh
git clone https://github.com/mujeeb-ali/ATM-Management-System.git
cd ATM-Management-System
```

1. Open the folder in IntelliJ IDEA with a JDK and mark `src` as the source root.
2. Add the bundled MySQL Connector/J and JCalendar JAR files to the module classpath.
3. Review [Connect.java](src/ATM_Management_System/Connect.java) for the database configuration. The repository does not include a root SQL setup script. Prepare a compatible local schema before trying database operations.
4. Run [ATM_Management_System.Login1](src/ATM_Management_System/Login1.java). The separate `src/Main.java` contains IDE sample code.

## Follow a transaction

Start at [Login1](src/ATM_Management_System/Login1.java) or [Signup1](src/ATM_Management_System/Signup1.java). The [transaction menu](src/ATM_Management_System/Transactions.java) leads to deposits, withdrawals, fast cash, balance enquiries, PIN changes and mini statements.

For a simple check, compare the balance before and after a test deposit, then review the mini statement. Keep the [icons directory](src/ATM_Management_System/icons) in place when running from an IDE.
