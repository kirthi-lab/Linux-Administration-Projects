# Linux Device Hardening

## Lab 01: SSH Security Hardening

### 1. Project Overview

This project focuses on securing SSH access to a Linux application server.

The main objective is to prevent unauthorized root access while allowing administrators to securely connect to the server using SSH.

### 2. Lab Environment

- Platform: KodeKloud
- Operating System: Linux (CentOS/RHEL)
- Service: OpenSSH
- Configuration File: `/etc/ssh/sshd_config`

### 3. Security Objectives

1. Disable direct root SSH login.
2. Allow SSH access using non-root users.
3. Understand SSH key-based authentication.
4. Validate SSH configuration changes.
5. Maintain secure administrative access.

---

## 4. Implementation

### Step 1: Check SSH Service Status

```bash
sudo systemctl status sshd
```

**Explanation:**

This command checks whether the SSH daemon is running.

The SSH daemon (sshd) is responsible for accepting incoming SSH connections.

### Step 2: Check Existing Root SSH Configuration

```bash
sudo grep -in permitrootlogin /etc/ssh/sshd_config
```

Check the effective configuration:

```bash
sudo sshd -T | grep permitrootlogin
```

**Explanation:**

- `grep`: Searches for specific text.
- `-i`: Performs a case-insensitive search.
- `-n`: Displays matching line numbers.
- `sshd -T`: Displays the effective SSH server configuration.

### Step 3: Verify Non-Root Administrative Access

Before disabling root login, ensure that a non-root user can connect to the server.

From the client computer:

```bash
ssh username@server-ip
```

Verify the logged-in user:

```bash
whoami
```

Check sudo privileges:

```bash
sudo -l
```

**Explanation:**

Disabling direct root login without confirming alternative administrative access could lock administrators out of the server.

### Step 4: Disable Direct Root SSH Login

Open the configuration file:

```bash
sudo vi /etc/ssh/sshd_config
```

Find the root login configuration and set:

```text
PermitRootLogin no
```

**Explanation:**

- `PermitRootLogin yes`: Allows direct root SSH login.
- `PermitRootLogin no`: Disables direct root SSH login.
- `PermitRootLogin prohibit-password`: Allows root login using permitted non-password authentication methods, such as SSH keys.

**Security Benefit:**

Disabling direct root SSH login reduces exposure to attacks targeting the root account.

### Step 5: Validate SSH Configuration

```bash
sudo sshd -t
```

**Explanation:**

This command validates the SSH server configuration syntax.

If no output is displayed and the exit status is zero, the syntax validation succeeded.

### Step 6: Reload SSH Service

```bash
sudo systemctl reload sshd
```

**Explanation:**

Reloading SSH applies the updated configuration.

Keep the existing SSH session open until the new configuration is successfully tested.

### Step 7: Verify Root Login Configuration

```bash
sudo sshd -T | grep permitrootlogin
```

Expected output:

```text
permitrootlogin no
```

**Explanation:**

This confirms the effective root login setting for the default connection context.

### Step 8: Test Root SSH Login Restriction

From the client computer:

```bash
ssh root@server-ip
```

Expected result:

```text
Permission denied (publickey).
```

The exact error message may vary.

The important result is that direct root SSH authentication is rejected.

### Step 9: Test Non-Root SSH Access

Connect using a normal Linux user:

```bash
ssh username@server-ip
```

Verify the username:

```bash
whoami
```

If the user has sudo privileges, execute:

```bash
sudo -i
```

Verify administrative access:

```bash
whoami
```

Expected output:

```text
root
```

**Explanation:**

Although direct root SSH login is disabled, authorized users can still perform administrative tasks through sudo.

---

## 5. Additional SSH Security Best Practices

### SSH Key-Based Authentication

SSH keys provide a secure authentication method without requiring SSH account passwords.

Generate an SSH key pair on the client:

```bash
ssh-keygen -t ed25519
```

Copy the public key to the server:

```bash
ssh-copy-id username@server-ip
```

Connect using the private key:

```bash
ssh -i ~/.ssh/id_ed25519 username@server-ip
```

**Important:**

Never upload private SSH keys to GitLab.

### Disable SSH Password Authentication

After verifying that SSH key authentication works, configure:

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
```

**Explanation:**

These settings disable SSH password authentication and keyboard-interactive authentication.

Before applying these changes, confirm that a non-root administrative user can authenticate using SSH keys.

### Additional Recommendations

- Restrict SSH access using firewall rules.
- Keep OpenSSH updated.
- Use strong SSH key passphrases.
- Monitor failed login attempts.
- Apply least-privilege access.
- Remove unused user accounts.
- Review sudo permissions regularly.

---

## 6. Troubleshooting

### Issue 1: SSH Configuration File Appears Empty

Check whether the file exists:

```bash
ls -l /etc/ssh/sshd_config
```

Display its contents:

```bash
sudo cat /etc/ssh/sshd_config
```

Search for the root login configuration:

```bash
sudo grep -in permitrootlogin /etc/ssh/sshd_config
```

If the file contains data but appears empty in the editor, investigate the terminal display and editor configuration.

### Issue 2: SSH Configuration Changes Are Not Applied

Validate the configuration:

```bash
sudo sshd -t
```

Check effective settings:

```bash
sudo sshd -T
```

Review additional SSH configuration files:

```bash
ls -l /etc/ssh/sshd_config.d/
```

Some Linux distributions use additional configuration files that affect SSH settings.

### Issue 3: SSH Service Fails to Reload

Check the service status:

```bash
sudo systemctl status sshd
```

Inspect service logs:

```bash
sudo journalctl -u sshd -n 50
```

Correct configuration errors before attempting another reload.

---

## 7. Verification Checklist

- [ ] SSH service status checked.
- [ ] Existing SSH configuration reviewed.
- [ ] Non-root SSH access verified.
- [ ] Sudo privileges verified.
- [ ] Direct root SSH login disabled.
- [ ] SSH configuration syntax validated.
- [ ] SSH service reloaded successfully.
- [ ] Root SSH login rejected.
- [ ] Non-root SSH login successful.
- [ ] Administrative access through sudo verified.

---

## 8. Key Learnings

This lab covers the following Linux security concepts:

1. SSH provides secure remote access to Linux servers.
2. The root account has unrestricted administrative privileges.
3. Disabling direct root SSH login reduces the attack surface.
4. Normal users can connect through SSH and use sudo for authorized administrative tasks.
5. SSH key authentication reduces reliance on passwords.
6. SSH configuration should be validated before applying changes.
7. Existing administrative access should be preserved while testing security changes.

---

## 9. Skills Demonstrated

- Linux Server Administration
- SSH Security Hardening
- Linux User Management
- SSH Configuration
- Sudo Privilege Management
- Linux Troubleshooting
- Systemd Service Management
- Security Best Practices

---

## 10. Conclusion

SSH hardening is an important part of Linux server security.

Disabling direct root SSH login reduces exposure to attacks targeting the root account while allowing authorized users to administer the server through SSH and sudo.

This KodeKloud lab provides practical experience with SSH configuration, Linux access management, and security validation.

**Note:** This README documents the lab procedure and security concepts. The verification checklist should be updated to reflect the steps actually completed and tested in the KodeKloud environment.
