# SQL Injection (DVWA, Security Level: Low)

## Payloads used
```sql
' OR '1'='1
' UNION SELECT user, password FROM users -- 
```

Extracted usernames and password hashes from the DVWA backend database.

## Mitigation: Prepared Statements
Rewriting the vulnerable query using parameterized queries treats user input
as data, not executable SQL, preventing the injection from altering query logic.

Example (PHP/PDO):
```php
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
```
