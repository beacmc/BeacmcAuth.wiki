# Information

Java version: **21**

Supported cores: **BungeeCord** (and forks), **Velocity**

Required plugins: [PacketEvents](https://modrinth.com/plugin/packetevents)

> [!CAUTION]
> Support for Bukkit, Spigot, Paper and other similar server cores will not be added.

# Features

**Licensed Login:** Automatic login for players who own a licensed account and have enabled premium mode using the `/premium` command.

**Email & Security Question:** Configure an SMTP server to allow players to recover their password via email. Players can also set a security question and use it during authentication to reset their password if they forget it.

**Social Network Linking:** Players can link their in-game account to **Discord** and **Telegram**. Linking allows additional account management features such as banning, kicking, and password resetting through the connected platform.

**Security:** Player passwords are securely hashed using the **BCrypt** algorithm. Protection against SQL injection is provided, and small delays are applied to database-related actions to reduce the effectiveness of automated attacks.

**Alternative Account Detection:** Administrators can search for possible alternative accounts by a player’s nickname using the `/alts` command.

**Flexible Configuration:** Most features can be configured through the plugin configuration files, allowing server owners to easily adapt the system to their needs.

**Database Support:** The plugin supports multiple database types (such as MySQL MariaDB, SQLite or PostgreSQL) to store player authentication data safely and efficiently.

**Proxy Support:** Designed to work with proxy servers such as **Velocity** and **BungeeCord**, making it suitable for large Minecraft networks.

**Account Management Tools:** Provides convenient commands and tools for administrators to manage player accounts, including password resets, and moderation actions.

# Installation

1. Download the plugin from the website or GitHub Actions.
2. Move the JAR file into the `./plugins` folder.
3. Do the same with PacketEvents.
4. Restart the server.
5. Enjoy the plugin.

# Commands

| Command         | Description                    | Permission       |
|-----------------|--------------------------------|----------------|
| /login <password> | Log in to your account        | NONE     |
| /register <password> | Register a new account      | NONE   |
| /changepassword <old> <new> | Change your password | NONE |
| /logout         | Log out of your account        | NONE    |
| /secret         | Setting up a security question        | NONE    |
| /email         | Email setup        | NONE    |
| /premium         | Switches the account to premium status        | beacmcauth.premium    |
| /crack         | Switches the account to crack status        | beacmcauth.crack    |
| /auth         | Administrative commands        | beacmcauth.admin    |
| /alts         | Search for alternative accounts        | beacmcauth.admin    |