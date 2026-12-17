# 🐧 Linux User, Group & Permission Administration
Linux Administration Laboratory — User and Access Management

A hands-on Linux administration experiment focused on creating and managing user accounts, organizing groups, modifying account details, and controlling file access through ownership, standard permissions, and Access Control Lists.

## 🔎 Experiment Overview

This experiment explores three important aspects of Linux security and administration:

| Area | Activities |
|---|---|
| 👤 User Administration | Account creation, renaming, deletion, and password modification |
| 👥 Group Administration | Group creation, user membership, and account information |
| 🔐 Access Management | File ownership, directory permissions, and ACL configuration |

These activities demonstrate how Linux manages multiple users and protects system resources through permission-based access control.

## 🎯 Aim

To understand and implement Linux commands for user and group administration, account management, file ownership, permission modification, and Access Control Lists (ACLs).

## 🧩 Administration Workflow

User Creation → Group Assignment → Account Modification → Ownership Management → Permission Configuration → ACL Verification

---

## 👤 Part A — User Account Administration

### 1. Create Multiple User Accounts

**Commands**
```bash
sudo adduser engineer_1
sudo adduser engineer_2
sudo adduser engineer_3
sudo adduser engineer_4
sudo adduser engineer_5
sudo adduser engineer_6
```

**Purpose**

Creates six Linux user accounts. The `adduser` utility also assists in setting up their home directories and login credentials.

### 2. Change Existing Usernames

**Commands**
```bash
sudo usermod -l e_1 engineer_1
sudo usermod -l e_2 engineer_2
sudo usermod -l e_3 engineer_3
sudo usermod -l e_4 engineer_4
sudo usermod -l e_5 engineer_5
```

**Purpose**

The `usermod -l` option changes the login name of an existing user account.

### 3. Remove a User Account

**Command**
```bash
sudo deluser e_1
```

**Purpose**

Deletes the specified user account from the system.

### 4. Update User Passwords

**Commands**
```bash
sudo passwd e_2
sudo passwd e_3
sudo passwd e_4
sudo passwd e_5
```

**Purpose**

The `passwd` utility allows the administrator to assign or update passwords for user accounts.

### 5. Create a User with a Custom Home Directory

**Command**
```bash
sudo useradd -m -d /home/jane jane
```

**Purpose**

Creates the user `jane` and generates a home directory at the specified location.

### 6. Create an Additional User

**Command**
```bash
sudo adduser alise_7
```

**Purpose**

Creates another Linux account using the interactive `adduser` utility.

### 7. Create a Guest Account

**Command**
```bash
sudo useradd -m guest_7
```

**Purpose**

Creates a user named `guest_7` along with a home directory.

---

## 👥 Part B — Group Administration

### 8. Create a New Group

**Command**
```bash
sudo addgroup devolp_1
```

**Purpose**

Creates a new Linux group named `devolp_1` for organizing user accounts.

### 9. Add Users to a Group

**Commands**
```bash
sudo adduser engineer_1 engineers
sudo adduser engineer_2 engineers
sudo adduser engineer_3 engineers
sudo adduser engineer_4 engineers
sudo adduser engineer_5 engineers
```

**Purpose**

Adds the specified users to the existing `engineers` group.

### 10. Assign a User to an Additional Group

**Command**
```bash
sudo usermod -a -G devolp_1 alise_7
```

**Purpose**

Adds `alise_7` to the `devolp_1` group.

The options are:

- `-a` — Appends the group without removing existing supplementary memberships.
- `-G` — Specifies the supplementary group.

### 11. Display User and Group Details

**Command**
```bash
id jane
```

**Sample Output**
```text
uid=1243(jane) gid=1291(jane)
groups=1291(jane)
```

**Information Provided**

- UID — Unique User ID.
- GID — Primary Group ID.
- Groups — Groups associated with the user.

---

## 📂 Part C — File Ownership and Permissions

### 12. Create a File and Change Its Ownership

**Commands**
```bash
touch file.txt

sudo chown jane:devolp_1 file.txt
```

**Purpose**

Creates an empty file and assigns `jane` as its owner and `devolp_1` as its group.

**Key Concept**

The `chown` command modifies file ownership and group association.

### 13. Modify Directory Access Permissions

**Command**
```bash
sudo chmod 550 /home/guest_7
```

**Permission Breakdown**

| Category | Permission | Meaning |
|---|---|---|
| Owner | 5 (r-x) | Read and execute |
| Group | 5 (r-x) | Read and execute |
| Others | 0 (---) | No access |

**Understanding the Numeric Values**

- `4` — Read
- `2` — Write
- `1` — Execute
- `5` — Read + Execute

Therefore, `550` provides read and execute permissions to the owner and group while denying access to others.

---

## 🛡️ Part D — Access Control Lists (ACL)

### 14. Create a Project File

**Command**
```bash
touch project.txt
```

**Purpose**

Creates an empty project file that will be used to demonstrate extended file permissions.

### 15. Create Manager Accounts

**Commands**
```bash
sudo useradd manager_7
sudo adduser manager_9
```

**Purpose**

Creates two additional user accounts for the permission management exercise.

### 16. Grant Specific ACL Permission

**Command**
```bash
sudo setfacl -m u:manager_9:w project.txt
```

**Purpose**

Grants write permission to `manager_9` for `project.txt` using an ACL entry.

**Command Breakdown**

| Component | Meaning |
|---|---|
| `setfacl` | Modifies Access Control Lists |
| `-m` | Adds or modifies an ACL entry |
| `u` | Specifies a user entry |
| `manager_9` | Target user |
| `w` | Write permission |
| `project.txt` | Target file |

ACLs allow administrators to assign permissions to individual users without changing the file's ownership.

### 17. Inspect the Configured ACL

**Command**
```bash
getfacl project.txt
```

**Sample Output**
```text
# file: project.txt
# owner: 25bcs134
# group: 25bcs134

user::rw-
user:manager_9:-w-
group::rw-
mask::rw-
other::r--
```

**Understanding the Output**

- `user::rw-` — File owner's permissions.
- `user:manager_9:-w-` — Write permission assigned to manager_9.
- `group::rw-` — Owning group's permissions.
- `mask::rw-` — Maximum effective permissions for named users and groups.
- `other::r--` — Permissions for other users.

The `getfacl` command displays the complete ACL configuration of the selected file.

---

## 🧰 Linux Command Reference

| Command | Primary Function |
|---|---|
| `adduser` | Create users interactively |
| `useradd` | Create user accounts |
| `addgroup` | Create groups |
| `usermod` | Modify user accounts |
| `deluser` | Delete user accounts |
| `passwd` | Change passwords |
| `id` | Display user and group IDs |
| `touch` | Create empty files |
| `chown` | Modify file ownership |
| `chmod` | Change file permissions |
| `setfacl` | Modify ACL entries |
| `getfacl` | Display ACL entries |

## 🔄 Account and Access Management Flow

```text
      CREATE USER
           |
           v
     SET PASSWORD
           |
           v
      CREATE GROUP
           |
           v
    ASSIGN GROUPS
           |
           v
   MODIFY USER DETAILS
           |
           v
   CHANGE FILE OWNER
           |
           v
  CONFIGURE PERMISSIONS
           |
           v
      APPLY ACL
           |
           v
    VERIFY ACCESS RULES
```

## 🔐 Understanding Linux Access Control

Linux uses a permission model based on three primary categories:

| Category | Description |
|---|---|
| User (Owner) | The account that owns the file |
| Group | Users belonging to the associated group |
| Others | All remaining users |

Standard permissions include:

- **Read (r):** Allows reading file contents.
- **Write (w):** Allows modifying file contents.
- **Execute (x):** Allows executing a file or accessing a directory.

ACLs extend this model by allowing additional permissions to be assigned to specific users and groups.

## 📊 Experiment Summary

| Practical Area | Commands | Skills Developed |
|---|---|---|
| User Creation | `adduser`, `useradd` | Account creation |
| Account Modification | `usermod`, `deluser`, `passwd` | Account administration |
| Group Management | `addgroup`, `usermod` | Group membership |
| User Identification | `id` | UID and GID inspection |
| File Management | `touch`, `chown` | File creation and ownership |
| Permission Control | `chmod` | Access restriction |
| Extended Permissions | `setfacl`, `getfacl` | Fine-grained access control |

## 🎓 Learning Outcomes

After completing this experiment, I gained practical experience in:

- Creating and managing Linux user accounts.
- Modifying usernames and deleting user accounts.
- Updating passwords for different users.
- Creating and managing Linux groups.
- Assigning users to supplementary groups.
- Inspecting user IDs and group memberships.
- Creating files and changing their ownership.
- Applying numeric permissions to directories.
- Configuring individual user permissions through ACLs.
- Examining extended permissions using `getfacl`.

## 💻 Laboratory Environment

| Component | Description |
|---|---|
| Operating System | Linux |
| Command Interpreter | Bash Shell |
| Administration Utilities | Linux User and Group Commands |
| File Security | Linux Permission Model |
| Extended Access Control | ACL |

## 🛠️ Practical Applications

The concepts covered in this experiment are useful in:

- Linux server administration
- Multi-user system management
- File and directory security
- Cloud infrastructure management
- DevOps environments
- Access control and cybersecurity

## 📝 Quick Revision

```text
adduser       → Create a user
useradd       → Add a user account
addgroup      → Create a group
usermod       → Modify user details
deluser       → Delete a user
passwd        → Change password
id            → Display user information
chown         → Change ownership
chmod         → Modify permissions
setfacl       → Set extended permissions
getfacl       → View ACL configuration
```

## ✅ Result

Successfully practiced Linux user and group administration, including account creation, modification, deletion, password management, group assignment, file ownership changes, directory permission configuration, and ACL-based access management.

The experiment provided practical understanding of Linux security mechanisms and how access to system resources can be controlled.

## 🌟 Skills Practiced

👤 User Account Administration  
👥 Group Management  
🔑 Password Administration  
📂 File Ownership  
🔐 Permission Management  
🛡️ Access Control Lists  
🐧 Linux System Administration

---

### 👩‍💻 Academic Information

**Course:** Linux Administration & Shell Programming Laboratory  
**Experiment:** User, Group, Permission and ACL Management  
**Program:** B.E. Computer Science and Engineering  
**Institution:** Mepco Schlenk Engineering College

*Manage users. Control permissions. Secure Linux resources.*
