# Linux Process Management

## Task 04: Troubleshooting Excessive Log File Growth

### 1. Project Overview

Linux servers run multiple background processes that generate log files for monitoring, debugging, and troubleshooting.

Sometimes, an application or background process continuously writes unnecessary information to a log file, causing excessive disk usage.

If left unresolved, this can consume available disk space and affect server performance.

This task demonstrates how to identify and terminate an unwanted process responsible for continuous log file growth without deleting the log file.

---

## 2. Problem Statement

A testing application is continuously writing data to a log file on a Linux server.

The application is no longer required, but it continues running in the background and generating log entries.

This causes the log file to grow continuously, potentially consuming available disk space.

### Requirements

- Identify the process responsible for writing to the log file.
- Verify the process details.
- Terminate the unwanted process.
- Preserve the existing log file.
- Confirm that the log file stops growing.

### Environment

- Operating System: Linux
- Log File: `/var/log/bad.log`
- Tools: `lsof`, `ps`, `kill`, `stat`, `tail`
- Required Access: Administrative privileges

---

## 3. Implementation

### Step 1: Investigate the Log File

Check whether the log file exists:

```bash
ls -lh /var/log/bad.log
```

**Command Explanation:**

- `ls`: Lists files and directories.
- `-l`: Displays detailed file information.
- `-h`: Displays file sizes in a human-readable format.
- `/var/log/bad.log`: Target log file.

**Purpose:**

To confirm that the log file exists and inspect its current size.

### Step 2: Monitor Log File Activity

Execute:

```bash
tail -f /var/log/bad.log
```

**Command Explanation:**

- `tail`: Displays the last lines of a file.
- `-f`: Continuously monitors newly appended content.
- `/var/log/bad.log`: Log file being monitored.

**Purpose:**

To observe whether new log entries are continuously being written.

Press `Ctrl + C` to stop monitoring.

### Step 3: Identify the Process Writing to the Log File

Execute:

```bash
sudo lsof /var/log/bad.log
```

**Command Explanation:**

- `sudo`: Executes the command with administrative privileges.
- `lsof`: Lists open files.
- `/var/log/bad.log`: File being investigated.

**Purpose:**

The `lsof` command helps identify processes that currently have the log file open.

Example output:

```text
COMMAND   PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
python3   2456  admin  3w   REG  8,1    123456   123 /var/log/bad.log
```

**Output Explanation:**

- `COMMAND`: Name of the process.
- `PID`: Process ID.
- `USER`: User running the process.
- `FD`: File descriptor.
- `TYPE`: Type of file.
- `NAME`: File accessed by the process.

In this example:

```text
COMMAND: python3
PID: 2456
FD: 3w
```

The `w` indicates that the file descriptor is open for writing.

**Note:** The PID and output shown above are illustrative examples.

### Step 4: Inspect the Identified Process

Execute:

```bash
ps -fp 2456
```

Replace `2456` with the actual PID identified in the previous step.

**Command Explanation:**

- `ps`: Displays process information.
- `-f`: Displays full-format process information.
- `-p`: Selects a specific process ID.

**Purpose:**

To inspect the process before terminating it.

This helps verify that the correct process has been identified.

### Step 5: Terminate the Unwanted Process

After confirming the process is no longer required, execute:

```bash
sudo kill 2456
```

Replace `2456` with the actual PID.

**Command Explanation:**

- `sudo`: Executes the command with administrative privileges.
- `kill`: Sends a signal to a process.
- `2456`: Process ID.

By default, the `kill` command sends the `SIGTERM` signal.

**SIGTERM (Signal 15):**

Requests that the process terminate gracefully.

This allows the application to perform cleanup operations before exiting.

### Step 6: Verify Process Termination

Execute:

```bash
ps -p 2456
```

**Explanation:**

This command checks whether the identified process is still running.

If the process has terminated, it should no longer appear as an active running process.

If the process continues running, investigate its state before taking further action.

### Step 7: Verify That Log File Growth Has Stopped

Check the current file size:

```bash
stat -c %s /var/log/bad.log
```

**Command Explanation:**

- `stat`: Displays file information.
- `-c`: Specifies the output format.
- `%s`: Displays file size in bytes.

Wait longer than the normal interval between log writes.

For example:

```bash
sleep 10
```

Check the file size again:

```bash
stat -c %s /var/log/bad.log
```

**Expected Result:**

The file size remains unchanged.

This indicates that the unwanted process is no longer continuously increasing the log file size.

### Step 8: Confirm That the Log File Still Exists

Execute:

```bash
ls -lh /var/log/bad.log
```

**Purpose:**

To verify that the log file has been preserved.

The requirement is to stop unnecessary logging without deleting the existing log file.

---

## 4. Understanding Linux Process Management

### What Is a Process?

A process is a running instance of a program.

Every process has a unique Process ID (PID).

Linux uses PIDs to identify, monitor, and manage running processes.

### What Is a File Descriptor?

A file descriptor is a numeric identifier used by a process to access an open file or another input/output resource.

For example:

```text
3w
```

This indicates that file descriptor 3 is open for writing.

### What Is SIGTERM?

SIGTERM is a signal used to request graceful process termination.

Example:

```bash
kill -15 2456
```

This is equivalent to:

```bash
kill 2456
```

### What Is SIGKILL?

SIGKILL immediately terminates a process without allowing it to perform normal cleanup.

Example:

```bash
sudo kill -9 2456
```

**Important:**

SIGKILL should generally be used only when graceful termination fails and immediate termination is necessary.

It should not be the first troubleshooting action.

---

## 5. Additional Troubleshooting Commands

### Check Disk Space

```bash
df -h
```

Displays filesystem disk usage.

### Check Log File Size

```bash
du -h /var/log/bad.log
```

Displays the disk space used by the log file.

### List Running Processes

```bash
ps aux
```

Displays information about running processes.

### Search for a Process by Name

```bash
pgrep -af python3
```

Displays matching process IDs and command lines.

### Monitor Processes

```bash
top
```

Displays real-time system process information.

### Check Open Files

```bash
sudo lsof /var/log/bad.log
```

Identifies processes currently holding the log file open.

---

## 6. Troubleshooting

### Issue 1: lsof Does Not Show Any Process

Possible reasons:

- The process has already terminated.
- The file is not currently open.
- The process opens and closes the file between writes.
- The log file is being written through another logging mechanism.

Check the file size over time:

```bash
stat -c %s /var/log/bad.log
```

Wait and check again.

### Issue 2: Permission Denied

Some processes require administrative privileges to inspect or terminate.

Use:

```bash
sudo lsof /var/log/bad.log
```

Verify sudo privileges:

```bash
sudo -l
```

### Issue 3: Process Continues Running After SIGTERM

Check the process:

```bash
ps -fp 2456
```

If the process does not terminate, investigate its state.

If graceful termination fails and the process must be stopped, SIGKILL may be considered:

```bash
sudo kill -9 2456
```

Use this only after confirming the correct process and understanding the potential impact.

### Issue 4: Log File Continues Growing

Possible reasons:

- Another process is writing to the file.
- The terminated process was automatically restarted.
- Multiple processes are writing to the same log file.
- A service manager is restarting the application.

Investigate again:

```bash
sudo lsof /var/log/bad.log
```

If the process is managed by systemd, identify the associated service before taking further action.

---

## 7. Security and Operational Best Practices

1. Always identify a process before terminating it.
2. Prefer graceful termination using SIGTERM.
3. Avoid using SIGKILL unless necessary.
4. Preserve log files when required for troubleshooting.
5. Monitor filesystem usage regularly.
6. Investigate applications generating excessive logs.
7. Configure appropriate log rotation policies.
8. Verify that the issue is resolved after terminating the process.

---

## 8. Verification Checklist

- [ ] Confirmed the log file exists.
- [ ] Observed continuous log file growth.
- [ ] Identified the process using `lsof`.
- [ ] Inspected the process using `ps`.
- [ ] Terminated the unwanted process.
- [ ] Verified process termination.
- [ ] Confirmed the log file stopped growing.
- [ ] Verified the log file was not deleted.

---

## 9. Key Learnings

This task demonstrates practical knowledge of:

- Linux process management
- Identifying processes using `lsof`
- Understanding Process IDs (PIDs)
- Inspecting processes using `ps`
- Understanding Linux file descriptors
- Terminating processes using `kill`
- Understanding SIGTERM and SIGKILL
- Monitoring log file growth
- Troubleshooting excessive disk usage
- Verifying system changes

---

## 10. Conclusion

Excessive log file growth can lead to disk space exhaustion and negatively affect Linux server performance.

Identifying the responsible process and terminating it safely is an important Linux administration and troubleshooting skill.

This task demonstrates a systematic troubleshooting approach:

1. Identify the problem.
2. Investigate the log file.
3. Locate the responsible process.
4. Verify the process details.
5. Terminate the unwanted process.
6. Confirm that log file growth has stopped.
7. Preserve the existing log file.

The exercise highlights the importance of understanding Linux processes, file descriptors, signals, and system monitoring when troubleshooting production-like environments.

**Note:** Process IDs and command outputs in this document are illustrative. Actual results depend on the system environment.
