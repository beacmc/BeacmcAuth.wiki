# Command list

| Command         | Description                    | Permission       |
|-----------------|--------------------------------|----------------|
| /login <password> | Log in to your account        | NONE     |
| /register <password> | Register a new account      | NONE   |
| /changepassword <old> <new> | Change your password | NONE |
| /logout         | Log out of your account        | NONE    |
| /secret         | Setting up a security question        | NONE    |
| /link `(configurable)`         | Account linking confirmation        | NONE    |
| /email         | Email setup        | NONE    |
| /premium         | Switches the account to premium status        | beacmcauth.premium    |
| /crack         | Switches the account to crack status        | beacmcauth.crack    |
| /auth         | Administrative commands        | beacmcauth.admin    |
| /alts         | Search for alternative accounts        | beacmcauth.admin    |

# Detailed Explanation

### `/login (password)`  
**Aliases:** `/log`, `/l`  
**Cooldown:** ~10 seconds  
Allows a player to log in with their account password.

---

### `/register (password) (password)`  
**Aliases:** `/reg`  
**Cooldown:** ~10 seconds  
Registers a new account with the provided password.  

> In the configuration, you can disable the `repeat-password` module. If disabled, players will only need to enter `/register (password)` to register.

---

### `/changepassword (old password) (new password)`  
**Aliases:** `/changepass`, `/cpass`, `/cp`  
**Cooldown:** ~10 seconds  
Changes the player’s account password securely.