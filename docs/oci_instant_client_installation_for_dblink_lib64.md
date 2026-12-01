# Installing Oracle Instant Client (OCI) in `/lib64` for DBLink to Oracle

This guide provides step-by-step instructions for installing and configuring the **Oracle Instant Client (OCI) library** on OceanBase OBServer nodes using the **ZIP distribution**, placing the libraries in the system directory `/lib64`. It is required when an **Oracle-mode tenant** uses the **DBLink feature** to read and write data on a remote Oracle database.

OceanBase loads the OCI library (`libclntsh.so`) inside the `observer` process. The library must therefore be installed and configured on **every OBServer node in the cluster**.

> **Important:** this procedure writes files to `/lib64`, a system library directory. You need **root privileges** (or `sudo` access), and the change affects all processes on the node.

---

## 1. Prerequisites

- **OceanBase V4.2.1 or later** (DBLink to Oracle is supported from this version onward).
- The `admin` user (the OS user that owns the OceanBase installation) on each OBServer node.
- **Root or passwordless `sudo` access** on each OBServer node, because `/lib64` is a protected system directory.
- **Download the OCI Basic ZIP package** from the [Oracle Instant Client download page](https://www.oracle.com/database/technologies/instant-client/downloads.html) and copy it to the OBServer node.
- The examples below assume the OS user is `admin`. Adjust to your environment.

---

## 2. Deploy the OCI Libraries into `/lib64`

Log in to the OBServer node as a user that can write to `/lib64` (for example, `root`, or `admin` with `sudo`).

### Step 2.1: Upload and Extract the ZIP in `/tmp`

Upload the downloaded ZIP package to `/tmp` on the OBServer node (e.g. with `scp`, SFTP, or your preferred file-transfer tool), then extract it. Extracting creates an `instantclient_12_2` subdirectory under `/tmp`:

```bash
cd /tmp
unzip instantclient-basic-linux.x64-12.2.0.1.0d.zip
```

### Step 2.2: Copy the Libraries to `/lib64`

Copy all ten required `.so` files from the extracted directory into `/lib64`:

```bash
cd /tmp/instantclient_12_2

sudo cp libclntshcore.so.12.1 /lib64
sudo cp libclntsh.so.12.1     /lib64
sudo cp libipc1.so            /lib64
sudo cp libmql1.so            /lib64
sudo cp libnnz12.so           /lib64
sudo cp libocci.so.12.1       /lib64
sudo cp libociei.so           /lib64
sudo cp libocijdbc12.so       /lib64
sudo cp libons.so             /lib64
sudo cp liboramysql12.so      /lib64
```

If you are logged in as `root`, omit `sudo`.

**Expected result:**

```
/lib64/
├── libclntsh.so
├── libclntsh.so.12.1
├── libclntshcore.so.12.1
├── libipc1.so
├── libmql1.so
├── libnnz12.so
├── libocci.so.12.1
├── libociei.so
├── libocijdbc12.so
├── libons.so
└── liboramysql12.so
```

> **Optional:** once the libraries are copied, you can clean up `/tmp`: `rm -rf /tmp/instantclient_12_2 /tmp/instantclient-basic-linux.x64-12.2.0.1.0d.zip`.

### Step 2.3: Create the `libclntsh.so` Symbolic Link

OceanBase loads the library under the exact name `libclntsh.so`, which does not exist in the package. Create a symbolic link in `/lib64` pointing to `libclntsh.so.12.1`:

```bash
cd /lib64
sudo ln -s libclntsh.so.12.1 libclntsh.so
```

* **Verification:** Run `ls -l /lib64/libclntsh.so` — it should show `libclntsh.so -> libclntsh.so.12.1`.

> If the symbolic link already exists and points to a different version, update it with `sudo ln -sf libclntsh.so.12.1 libclntsh.so`.

---

## 3. Verify the Installation

### Step 3.1: Check Library Dependencies

Confirm that every dependency of `/lib64/libclntsh.so` resolves (no `not found` entries):

```bash
ldd /lib64/libclntsh.so
```

If a required dependency is missing, install the corresponding OS package (e.g. `libaio`) or contact support before using DBLink.

> **Note:** the `observer` process must be restarted to pick up the new environment and load the OCI libraries. Restart the OBServer node using your standard restart procedure (OCP, obcluster, or systemd).

### Step 3.2: Repeat on All Nodes

Repeat sections **1–3.1** on **every OBServer node** in the cluster. DBLink requests can be executed on any node, so all of them must have OCI configured identically.

---

## 4. Create and Test a DBLink

Once OCI is configured on all nodes, connect to the **Oracle-mode tenant** with `obclient` and create a database link to the remote Oracle database:

```sql
CREATE DATABASE LINK ora_link
  CONNECT TO oracle_user IDENTIFIED BY 'oracle_password'
  OCI '(DESCRIPTION =
         (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.100)(PORT = 1521))
         (CONNECT_DATA = (SERVICE_NAME = ORCL)))';
```

Test the link by querying a remote table:

```sql
SELECT * FROM some_table@ora_link;
```

To drop the link when it is no longer needed:

```sql
DROP DATABASE LINK ora_link;
```

---

## 5. Troubleshooting

| Symptom | Likely Cause | Action |
| :--- | :--- | :--- |
| Permission denied while copying | User lacks write access to `/lib64` | Run the `cp` and `ln` commands as `root` or with `sudo` |
| `libclntsh.so` fails to load / DBLink errors | Symbolic link missing or wrong path | Recheck section 2.3 |
| `ldd /lib64/libclntsh.so` shows `not found` | Missing OS-level dependency | Install the missing OS package (e.g. `libaio`) |
| `observer` process crashes after OCI setup | Wrong OCI version or mixed `.so` files from multiple versions | Use only the package matching your OceanBase version and platform, and do not mix `.so` files from different versions |
| Works on one node but not another | OCI configured on some nodes only | Apply the configuration to **all** OBServer nodes |

---

## 6. Summary Cheat Sheet

| Task | Command |
| :--- | :--- |
| Extract OCI | `cd /tmp && unzip instantclient-basic-linux.x64-12.2.0.1.0d.zip` |
| Copy libraries | `sudo cp /tmp/instantclient_12_2/*.so* /lib64` (ten `.so` files) |
| Required entry point | `cd /lib64 && sudo ln -s libclntsh.so.12.1 libclntsh.so` |
| Verify dependencies | `ldd /lib64/libclntsh.so` |

---

## References

- [OceanBase Documentation — Install and configure OCI (Chinese)](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000001430988)
- [OceanBase OCP Documentation — Install and configure OCI (English)](https://en.oceanbase.com/docs/common-ocp-10000000004076084)
- [Oracle — Installing Oracle Instant Client](https://docs.oracle.com/en/database/oracle/oracle-database/19/lacli/installing-oracle-instant-client.html)
