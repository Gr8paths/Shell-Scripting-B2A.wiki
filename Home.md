
## What is Shell Script?
A **shell script** is a text file containing a series of commands for a Unix-based operating system. It is primarily used to automate repetitive tasks by running shell commands in a sequence, streamlining workflows, and improving efficiency.

### Why Use Shell Scripts?
- **Automation**: Reduce human error and save time by automating recurring tasks like backups, updates, and reports.
- **Efficiency**: Execute complex operations with simple, easy-to-read code.
- **Flexibility**: Handle diverse system tasks from network monitoring to batch processing.
- **Custom Solutions**: Automate tasks that GUI tools can't handle.

### Advantages of Shell Scripting:
1. **Task Automation**: Automates repetitive jobs, reducing manual intervention.
2. **Simple Syntax**: Easier to learn compared to other programming languages.
3. **Portability**: Runs across various Unix-like systems with minimal changes.
4. **Integration**: Integrates easily with other tools, commands, and languages.

### Disadvantages of Shell Scripting:
1. **Limited GUI Support**: Best for command-line tasks, not suited for GUI applications.
2. **Performance**: Slower compared to compiled languages for large-scale operations.
3. **Error Handling**: Lacks robust error handling features.
4. **Security**: Incorrectly written scripts can create security vulnerabilities.

### When to Use Shell Scripts:
- **System Administration**: Manage user accounts, disk usage, or automate updates.
- **Automating Backups**: Regular file, database, or configuration backups.
- **Task Scheduling**: Use cron jobs to schedule automated tasks.
- **Quick Prototyping**: Write rapid solutions for small automation tasks.

### Key Concepts to Learn:
1. **Basic Commands**: `ls`, `cd`, `cp`, `rm`, etc.
2. **Variables**: Use of variables to store data.
3. **Conditionals**: `if`, `else`, and `elif` to make decisions.
4. **Loops**: Repetition with `for`, `while`, and `until`.
5. **Functions**: Reusable code blocks to modularize scripts.
6. **Error Handling**: Handle potential errors using exit statuses.
7. **File Handling**: Read and write to files via shell scripts.
8. **Cron Jobs**: Schedule tasks to run at specific times.

---

## Real-World Cron Job Scenarios

### **1. Daily Backup Script**
- Automate file backups every day at midnight.

```bash
#!/bin/bash
# Daily Backup Script
SOURCE="/var/www/html"
DEST="/backup/html_backup_$(date +%Y%m%d).tar.gz"
tar -czf $DEST $SOURCE

Cron job
0 0 * * * /path/to/backup.sh

---

## ![Gr8paths]("C:\Users\91879\Downloads\Gr8paths.jpeg")2. Database Backup
**Problem Statement**: Databases are critical for applications and need regular backups to safeguard against data loss. Manual backups can be time-consuming.

**Solution**: Automate the MySQL database backup process with a script that dumps the database to a SQL file, timestamped for easy retrieval.

```bash
#!/bin/bash
# MySQL Backup Script
DB_USER="root"
DB_PASS="password"
DB_NAME="mydatabase"
DEST="/backup/db_backup_$(date +%Y%m%d).sql"
mysqldump -u $DB_USER -p$DB_PASS $DB_NAME > $DEST

Cron job
0 1 * * * /path/to/mysql_backup.sh


### **3. Send Daily Report**
**Problem Statement**: Management needs daily reports on server health and resource usage. Manual reporting can delay decision-making.

**Solution**: Automate report generation and sending via email to keep management informed about the server status.

```bash
#!/bin/bash
# Send Daily Report Script
REPORT="/var/reports/daily_report.txt"
echo "Daily Server Report" > $REPORT
echo "CPU Usage:" >> $REPORT
top -bn1 | grep "Cpu(s)" >> $REPORT
echo "Memory Usage:" >> $REPORT
free -m >> $REPORT
mail -s "Daily Server Report" admin@example.com < $REPORT


### **4. System Updates**
**Problem Statement**: Keeping the system updated is crucial for security and performance, but manually checking for updates can be cumbersome.

**Solution**: Automate the update process with a script that checks for and installs system updates.

```bash
#!/bin/bash
# System Update Script
apt-get update && apt-get upgrade -y



### **5. Monitoring Disk Usage**
**Problem Statement**: Disk space issues can lead to system failures. Regular monitoring is essential to prevent unexpected downtime.

**Solution**: Create a script that checks disk usage and sends an alert email if usage exceeds a specified threshold.

```bash
#!/bin/bash
# Disk Usage Monitor Script
THRESHOLD=80
USAGE=$(df / | grep / | awk '{ print $5 }' | sed 's/%//g')

if [ "$USAGE" -gt "$THRESHOLD" ]; then
    echo "Disk usage is above ${THRESHOLD}%. Current usage is ${USAGE}%." | mail -s "Disk Space Alert" admin@example.com
fi

