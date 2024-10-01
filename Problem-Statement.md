## **Problem Statement: Log File Rotation and Archival**

In an IT environment, managing log files efficiently is crucial for preventing disk space exhaustion and ensuring system stability. Logs can grow quickly in size, and if not rotated and archived, they can consume significant amounts of disk space, leading to system failures. Manually managing log files can be time-consuming and error-prone. The task is to automate the following:

1. **Log Rotation**: Automatically rotate log files that are actively being written to.
2. **Compression**: Compress the rotated logs to save space.
3. **Archival**: Move the compressed logs to an archive directory.
4. **Cleanup**: Automatically delete logs older than 30 days from the archive directory.
5. **Error Handling**: The script should handle potential errors (e.g., disk space exhaustion) and notify system administrators when errors occur.

The script will be used to manage logs in the `/var/log/myapp` directory and ensure that the server does not run out of space due to unchecked log file growth.

### **Use Cases**:

1. **Disk Space Management**: 
   - Automate the rotation of large log files to prevent disk space from being exhausted by growing log files.
   
2. **Efficient Log Archival**: 
   - Compress logs during the rotation process, reducing the size of log files and efficiently managing disk space.

3. **Error Monitoring**: 
   - Send email notifications to the system administrator if the script encounters any errors during log rotation or cleanup.

4. **Automated Cleanup**: 
   - Automatically delete log files older than 30 days, ensuring that disk space is not wasted on outdated logs.

---

### **Test Cases**:

1. **Test Case 1: Log File Compression**
   - **Scenario**: Log file rotation and compression.
   - **Input**: A `.log` file in `/var/log/myapp`.
   - **Expected Output**: The log file should be compressed into a `.gz` archive in `/var/archive/logs` and the original log file should be emptied.
   - **Pass Criteria**: 
     - The compressed file exists in `/var/archive/logs`.
     - The original log file is cleared.

2. **Test Case 2: Log Rotation Error Handling**
   - **Scenario**: Simulate an error during log rotation (e.g., disk space exhaustion).
   - **Input**: A full disk that prevents the script from compressing the logs.
   - **Expected Output**: The script should send an error email to the administrator and exit with an error code.
   - **Pass Criteria**: 
     - An error email is sent to the admin.
     - The script exits with a non-zero status code.

3. **Test Case 3: Deletion of Old Logs**
   - **Scenario**: Automatically remove logs older than 30 days.
   - **Input**: Logs older than 30 days in `/var/archive/logs`.
   - **Expected Output**: All logs older than 30 days should be removed from the archive directory.
   - **Pass Criteria**: 
     - No log files older than 30 days remain in `/var/archive/logs`.

4. **Test Case 4: Successful Execution**
   - **Scenario**: Successful log rotation, compression, and deletion of old logs.
   - **Input**: A set of logs in `/var/log/myapp`.
   - **Expected Output**: All logs are compressed and rotated, and logs older than 30 days are removed.
   - **Pass Criteria**: 
     - No error emails are sent.
     - The process completes successfully, with logs compressed and old logs deleted.