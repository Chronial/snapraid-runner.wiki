If you want to use snapraid-runner to send mails via a gmail account, you need to go into your google account then `Security` → `App Passwords` and create a new password.

Then set the following values in your  `snapraid-runner.conf`:

```ini
[smtp]
host = smtp.gmail.com
port = 587
ssl = false
tls = true
user = <your gmail address> 
password = <app password>
```