# Linux User Management

## Task 02: Create a Service Account with a Non-Interactive Shell

### 1. Project Overview

Linux servers often require dedicated user accounts for running background services, monitoring agents, and automated processes.

These accounts do not require interactive shell access.

This task demonstrates how to create a Linux service account with a non-interactive shell using standard Linux administration commands.

---

## 2. Scenario

A system administration team requires a dedicated service account for an automated backup application.

The account must exist on the application server but should not allow interactive shell login.

### Requirements

- Server: Application Server
- Hostname: `app-server01`
- Username: `backupsvc`
- Shell: `/sbin/nologin`
- Purpose: Backup service account

---

## 3. Implementation

### Step 1: Connect to the Application Server

Connect to the application server using SSH:

```bash
ssh admin@app-server01
```

**Explanation:**

- `ssh`: Establishes a secure remote connection.
- `admin`: Existing administrative user.
- `app-server01`: Target application server.

### Step 2: Create the Service Account

Execute:

```bash
sudo useradd -s /sbin/nologin backupsvc
```

**Command Explanation:**

- `sudo`: Executes the command with administrative privileges.
- `useradd`: Creates a new Linux user.
- `-s`: Specifies the user's login shell.
- `/sbin/nologin`: Prevents interactive shell access.
- `backupsvc`: Name of the service account.

**Security Benefit:**

The account can be used by authorized background processes without providing an interactive login shell.

### Step 3: Verify User Creation

```bash
id backupsvc
```

**Explanation:**

The `id` command displays the user's UID, GID, and group memberships.

Expected result:

The system displays account information for `backupsvc`.

### Step 4: Verify the Assigned Shell

```bash
getent passwd backupsvc
```

Example output:

```text
backupsvc:x:1001:1001::/home/backupsvc:/sbin/nologin
```

**Explanation:**

The final field confirms that the account uses `/sbin/nologin`.

The UID, GID, and home directory depend on the system configuration.

### Step 5: Test the Non-Interactive Shell

Execute:

```bash
sudo -u backupsvc /sbin/nologin
```

Expected output:

```text
This account is currently not available.
```

The exact message may vary depending on the Linux distribution.

---

## 4. Why Use a Non-Interactive Shell?

Non-interactive shells are commonly used for accounts that run applications or automated services.

Examples include:

- Backup agents
- Monitoring services
- Application service accounts
- Automated background processes
- Scheduled maintenance tasks

---

## 5. Security Benefits

1. Prevents normal interactive shell access.
2. Reduces unnecessary administrative exposure.
3. Supports separation of service and administrator accounts.
4. Helps enforce the principle of least privilege.
5. Reduces the risk associated with unnecessary interactive access.

**Note:** A non-interactive shell does not completely disable an account or prevent all forms of authentication and command execution.

---

## 6. Verification Checklist

- [ ] Connected to the application server.
- [ ] Created the service account `backupsvc`.
- [ ] Assigned `/sbin/nologin`.
- [ ] Verified account creation using `id`.
- [ ] Verified the assigned shell using `getent passwd`.
- [ ] Confirmed the non-interactive shell restriction.

---

## 7. Key Learnings

This task demonstrates practical knowledge of:

- Linux user account management
- Creating service accounts using `useradd`
- Configuring non-interactive login shells
- Understanding `/etc/passwd`
- Verifying Linux account properties
- Applying least-privilege security principles

---

## 8. Conclusion

Creating dedicated service accounts with non-interactive shells is a common Linux administration practice.

It allows applications and background services to operate under dedicated user identities without providing unnecessary interactive shell access.

This task demonstrates Linux user management, service account configuration, and basic system security principles.

**Note:** The hostname and username are illustrative examples. Verification results should be recorded only after the corresponding commands have been tested.
