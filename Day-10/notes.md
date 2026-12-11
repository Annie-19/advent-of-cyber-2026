# Day 10: SQL Injection – Authentication Bypass 🎄

Today, I explored SQL Injection (SQLi) and learned how attackers can exploit poorly handled user input to bypass authentication.

### What I learned
- How SQL queries are structured during login authentication.
- How SQL injection manipulates database queries.
- How tautologies such as `1=1` can alter query logic.
- How SQL comments (`--`) can disable the remaining part of a query.
- How authentication bypass can expose restricted application areas.
- Why parameterised queries are important for preventing SQL injection.

### Practical Experience
I worked through the Bank of Wareville admin portal challenge, where I examined a live SQL Query Preview and experimented with input to understand how the underlying query changed.

I successfully bypassed the login and accessed the admin dashboard, where I explored the security implications and prevention techniques.

### Security Takeaway
Never trust user input. Developers should use parameterised queries (prepared statements) rather than directly concatenating user input into SQL statements.

### Resources
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [TryHackMe SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionintroduction)

**Day 10 completed!** 🔐🎄
