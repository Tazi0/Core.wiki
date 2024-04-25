1. Execute this query in the database:
```sql
CREATE DATABASE IF NOT EXISTS `koth`;
USE `koth`;

CREATE TABLE IF NOT EXISTS `users` (
  `steamID` varchar(50) NOT NULL,
  `discordID` varchar(50) NOT NULL,
  `cash` varchar(50) NOT NULL DEFAULT '0',
  `level` varchar(50) NOT NULL DEFAULT '0',
  `xp` varchar(50) NOT NULL DEFAULT '0',
  `lastLoggedIn` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `deaths` varchar(50) NOT NULL DEFAULT '0',
  `kills` varchar(50) NOT NULL DEFAULT '0',
  `streak` varchar(50) NOT NULL DEFAULT '0',
  `vehicles` mediumtext,
  `weapons` mediumtext,
  PRIMARY KEY (`steamID`),
  UNIQUE KEY `discordID` (`discordID`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1
```
2. Download & Install the dependencies KOTH Core relies on: [MySQL Async](https://github.com/brouznouf/fivem-mysql-async) & [MenuV](https://github.com/ThymonA/menuv)
3. Download the Core (this repository)
4. Put the `core-main` folder in the resource folder and rename it to `core`.
5. Open your `server.cfg` and add `start core`
6. Make sure everything is set up & then start the server.