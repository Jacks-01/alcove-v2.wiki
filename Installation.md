
## Installation

Before anything, make sure you run `npm i` to download the required dependencies. 

To run Alcove, you must create a system configuration and any number of machine configurations. The system configuration controls general behavior such as where to send email notifications, and each machine configuration specifies how to backup that machine.

To create a system configuration, create a file in `<project_root>/config` called `alcove.ini` with the contents of <project_root>/config/alcove.ini.example`. [Here](./developer-config-examples.md#system-configuration) is the full system configuration file if you want to copy paste it, otherwise you can modify the settings to your needs with the table below.

Here are the settings that you can set/uncomment:

| Option Name | Option Value | Explanation |
|:------------|:-------------|:------------|
| `log_level` | `'DEBUG'` | Shows all log messages with severity of `DEBUG` or greater |
| `data_dir` | `'data/'` | Saves backups in `<project_root>/data` |
| `secure.key` | `'./etc/alcove/ssl/ssl.key'` | Uses `ssl.key` for HTTPS |
| `secure.cert` | `'./etc/alcove/ssl/ssl.crt'` | Uses `ssl.crt` for HTTPS |
| `summary_schedule` | `'0,1,2,3,4,5,6;[17:01]'` | Sends summary emails at 17:01 UTC every day of the week |
| `email_to[]` | `'your.email@gmail.com'` | Where to send summary emails; this should probably be a spam email |
| `email_from` | `'your.email@gmail.com'` | ~~Where to send summary emails from; this can be the same as `email_to[]`; if you are using a Gmail account, you must allow access from "less secure apps" as per [this article](https://support.google.com/accounts/answer/6010255)~~ ***This feature has been deprecated as of 05/2022.***|
| `notifications.smtp.host` | `'smtp.gmail.com'` | The host of the SMTP server; `smtp.gmail.com` if `email_from` is a Gmail account |
| `notifications.smtp.port` | `587` | The port of the SMTP server; `587` if `email_from` is a Gmail account |
| `notifications.smtp.user` | `'your.email@gmail.com'` |  The same email as `email_from` |
| `notifications.smtp.pass` | `'your_password'` | The password to `email_from` |

Next we need a machine configuration file. Create a file in `<project_root>/config/machines/` named `machine.ini`, with the contents of `<project_root>/config/machines/machine.ini.example`. [Here](./developer-config-examples.md#machine-configuration) is the full machine configuration file if you want to copy and paste it, otherwise you can modify the settings to your needs with the table below.

Here are the settings that you can set/uncomment:

| Option Name | Option Value | Explanation |
|:------------|:-------------|:------------|
| `name` | `alpha` | Sets the machine name to `alpha` (this can be whatever you want) |
| `host` | `localhost` | Backs up the Docker container itself |
| `backup_directories[]` | `/backup-test` | Backs up the contents of `/backup-test` |
| `ignore_extensions[]` | `.testignored` | Does not back up files with the extension `.testignored` |
| `ignore_files[]` | `/backup-test/ignored` | Does not back up files in the directory `/backup-test/ignored` |
| `ignore_files[]` | `/backup-test/ignore-me.txt` | Does not back up the file `/backup-test/ignore-me.txt` |
| `schedule` | `"0,1,2,3,4,5,6(7)\|1(4);[17:00]"` | Backs up the machine at 17:00 UTC every day; keeps the last 7 copies of backups from everyday and the last 4 copies of Monday backups |

Next, you will need a SSL certificate because the NodeJS server requires HTTPS communication. From `<project_root>/config/ssl` 

Use the following two commands to create an ECDSA key and self-signed cert.

```
openssl ecparam -out ssl.key -name prime256v1 -genkey
openssl req -x509 -new -key ssl.key -out ssl.crt -days 365 -subj "/C=US/ST=Iowa/L=Coralville/O=Bio::Neos, Inc./CN=localhost"
```

Trouble? Try RSA instead:
```
openssl genrsa -out ssl.key 2048
```

Alcove uses Docker to create a container for the system to run, visit https://www.docker.com/products/docker-desktop/ to download docker desktop for whichever OS you are using.

Now that the config files are setup, let's try running the container to make sure we don't have any errors. From the project directory, run

```
cd ./docker
```

Now that you are in the docker folder, run the container using 

```
 docker-compose up
```
This will setup the container, and allow Alcove to start backing up your system according to your config files. 

***If you are on windows, you may get the following error***
```
alcove-dev  | /usr/bin/env: 'sh\r': No such file or directory
alcove-dev exited with code 127
```
This error is occuring because of a line ending conflict. You can resolve this by changing the following files from CRLF to LF:
- `docker-entrypoint.sh`
- `docker-compose.yml`
- `machine.ini`
- `alcove.ini`

