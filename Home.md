# EyesOfNetwork advanced notifier unit.
This is the code of EyesOfNetwork advanced notifier

## Most important change on rules and commands configuration
* Introduce in release v2.1 a new field in notifier.rules configuration line in end of line. This field manage notification tracking or not (0 == tracking disables, 1 == tracking enabled)
* VERY IMPORTANT : all notifications command (in notifier.cfg) MUST BE in standard format if you use specific notification with match on state !
 * Example if you have a specific command to send custom email on CRITICAL state, the command ___must be___ in format « command-nameSTATE ». You choose all name of « command-name » but the ending is compulsory in tune with nagios state. (See notifier.cfg for explicit examples)

## To think
Is necessary to create notifier database before start using EON advanced notification.

### Create database
A script exist to automaticaly create database on running system if default mysql root password as not changed :
> docs/db/create_database.sh

Just launch this script to create database.

## Troubleshooting
Notifier manual execution command :
```bash
./notifier.pl -t <host|service> -c <config_file_path> -r <rules_file_path> -T <YYYY-MM-DD-HH:mm:ss> -h <hostname> -A <hostgroup> -B <servicegroup> -s <servicename> -e <state> -i <hostaddress> -n <method> -C <contact_email> -O <output> -X <YYYY-MM-DD-HH:mm:ss> -Y <notification_number> -N <contact_pager>
```
### SQL Syntax error
If you have an SQL Syntax error at notifier execution, probably you've not authorized characters in message body as quote or doublequote. Check this.
### Tracking not work
1. Check if you’ve correctly activate tracking option in rules file (Last field on each rules file line).
2. Check if your commande name have the correct form as <command_def><STATE> (example: sms-appCRITICAL).

