# Linux User Management

## Task: Create a Temporary Linux User with an Expiry Date

### 1. Project Overview

In Linux environments, temporary user accounts are often required for developers, contractors, and external support teams.

These accounts should have a defined expiration date to prevent unnecessary access after the assignment is completed.

This task demonstrates how to create a temporary Linux user account with an automatic account expiration date.

---

## 2. Scenario

A developer requires temporary access to a Linux application server for a limited project assignment.

The system administration team must create a user account that automatically expires on a specified date.

### Requirements

- Server: Application Server
- Hostname: `app-server01`
- Username: `tempdev`
- Account Expiry Date: `2027-03-28`
- Purpose: Temporary developer access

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

### Step 2: Create the Temporary User

Execute:

```bash
sudo useradd -e 2027-03-28 tempdev
```

**Command Explanation:**

- `sudo`: Executes the command with administrative privileges.
- `useradd`: Creates a new Linux user.
- `-e`: Specifies the account expiration date.
- `2027-03-28`: Date on which the account expires.
- `tempdev`: Name of the temporary user.

**Explanation:**

The account is created with an expiration date.

Once the expiration date is reached, the account becomes expired and normal login authentication is denied.

### Step 3: Verify User Creation

```bash
id tempdev
```

**Explanation:**

The `id` command displays the user's UID, GID, and group memberships.

Expected result:

The system displays account information for `tempdev`.

### Step 4: Verify Account Expiration Date

Execute:

```bash
sudo chage -l tempdev
```

**Explanation:**

The `chage` command displays account and password aging information.

The `-l` option lists the account expiration details.

Expected output includes:

```text
Account expires : Mar 28, 2027
```

The exact date format may vary depending on the system locale.

### Step 5: Verify Account Information

Execute:

```bash
getent passwd tempdev
```

**Explanation:**

This command retrieves the user's account information from the system's configured user database.

It displays:

- Username
- User ID (UID)
- Group ID (GID)
- User information
- Home directory
- Login shell

Note: The account expiration date is not displayed by this command.

### Step 6: Verify Expiration in the Shadow Database

Execute:

```bash
sudo grep '^tempdev:' /etc/shadow
```

**Explanation:**

The `/etc/shadow` file stores password aging and account expiration information for local users.

The eighth field contains the account expiration date, represented as the number of days since January 1, 1970.

**Security Note:**

Access to `/etc/shadow` requires elevated privileges because it contains sensitive authentication information.

Avoid publishing actual shadow file entries in public repositories.

---

## 4. Why Use Account Expiration?

Temporary user accounts are commonly required for:

- External contractors
- Temporary developers
- Project-based assignments
- Third-party support teams
- Short-term administrative access

Account expiration helps ensure that temporary access does not remain active indefinitely.

---

## 5. Security Benefits

1. Automatically restricts account access after the expiration date.
2. Reduces the risk of forgotten temporary accounts.
3. Supports least-privilege access management.
4. Helps enforce organizational access policies.
5. Reduces unnecessary long-term access.

**Important:**

Account expiration does not automatically delete the user account or remove its files.

Expired accounts may still require administrative cleanup.

---

## 6. Additional User Management Commands

### Modify an Existing User's Expiration Date

```bash
sudo usermod -e 2027-04-30 tempdev
```

This changes the account expiration date.

### Remove Account Expiration

```bash
sudo usermod -e "" tempdev
```

This removes the configured account expiration date.

### Lock the User Account

```bash
sudo usermod -L tempdev
```

This locks the user's password.

Note: Password locking alone does not necessarily disable all authentication methods, including SSH key authentication.

### Delete the User Account

```bash
sudo userdel tempdev
```

This removes the user account but normally preserves the user's home directory.

To remove the user and their home directory:

```bash
sudo userdel -r tempdev
```

**Warning:**

Deleting a user's home directory may permanently remove important data.

Always verify that the data is no longer required before deleting it.

---

## 7. Troubleshooting

### Issue 1: User Already Exists

Check whether the user exists:

```bash
id tempdev
```

If the account already exists, modify its expiration date instead of creating it again:

```bash
sudo usermod -e 2027-03-28 tempdev
```

### Issue 2: Incorrect Expiration Date

Check the configured date:

```bash
sudo chage -l tempdev
```

Correct the date:

```bash
sudo chage -E 2027-03-28 tempdev
```

### Issue 3: Permission Denied

User management commands require administrative privileges.

Verify sudo access:

```bash
sudo -l
```

---

## 8. Verification Checklist

- [ ] Connected to the application server.
- [ ] Created the temporary user `tempdev`.
- [ ] Configured the expiration date as `2027-03-28`.
- [ ] Verified user creation using `id`.
- [ ] Verified account expiration using `chage -l`.
- [ ] Verified account information using `getent passwd`.
- [ ] Confirmed the configured expiration date.

---

## 9. Key Learnings

This task demonstrates practical knowledge of:

- Linux user account management
- Creating temporary user accounts
- Configuring account expiration dates
- Understanding the `useradd -e` option
- Managing account expiration using `chage`
- Understanding `/etc/passwd` and `/etc/shadow`
- Applying least-privilege access principles
- Managing temporary access securely

---

## 10. Conclusion

Creating temporary Linux user accounts with expiration dates is an important access management practice.

It ensures that users requiring short-term access do not retain unnecessary access after their assignments end.

This task demonstrates practical Linux administration skills involving user creation, account expiration management, verification, and security best practices.

**Note:** The hostname and username are illustrative examples. The verification checklist should reflect the steps actually completed and tested.
