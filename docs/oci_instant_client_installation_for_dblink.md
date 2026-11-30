# Installing Oracle Instant Client (OCI) on OBServer Nodes for DBLink to Oracle

This guide provides step-by-step instructions for installing and configuring the **Oracle Instant Client (OCI) library** on OceanBase OBServer nodes using the **ZIP distribution**. It is required when an **Oracle-mode tenant** uses the **DBLink feature** to read and write data on a remote Oracle database.

OceanBase loads the OCI library (`libclntsh.so`) inside the `observer` process. The library must therefore be installed and configured on **every OBServer node in the cluster**.

---

## 1. Prerequisites

- **OceanBase V4.2.1 or later** (DBLink to Oracle is supported from this version onward).
- The `admin` user (the OS user that owns the OceanBase installation) on each OBServer node.
- **Download the OCI Basic ZIP package** from the [Oracle Instant Client download page](https://www.oracle.com/database/technologies/instant-client/downloads.html) and copy it to the OBServer node.
- The examples below assume the OceanBase installation directory is `/home/admin/oceanbase` and the OS user is `admin`. Adjust both to your environment.

---

## 2. Deploy the OCI Libraries into the OceanBase Home

Log in to the OBServer node as the `admin` user. The OceanBase installation directory is assumed to be `/home/admin/oceanbase`; OceanBase loads the OCI libraries from its `lib` subdirectory.

### Step 2.1: Create the `lib` Directory (If Missing)

```bash
mkdir -p /home/admin/oceanbase/lib
```

### Step 2.2: Upload and Extract the ZIP in `/tmp`

Upload the downloaded ZIP package to `/tmp` on the OBServer node (e.g. with `scp`, SFTP, or your preferred file-transfer tool), then extract it. Extracting creates an `instantclient_12_2` subdirectory under `/tmp`:

```bash
cd /tmp
unzip instantclient-basic-linux.x64-12.2.0.1.0d.zip
```

### Step 2.3: Copy the Libraries to `/home/admin/oceanbase/lib`

Copy all ten required `.so` files from the extracted directory into `/home/admin/oceanbase/lib`:

```bash
cd /tmp/instantclient_12_2

cp libclntshcore.so.12.1 /home/admin/oceanbase/lib
cp libclntsh.so.12.1     /home/admin/oceanbase/lib
cp libipc1.so            /home/admin/oceanbase/lib
cp libmql1.so            /home/admin/oceanbase/lib
cp libnnz12.so           /home/admin/oceanbase/lib
cp libocci.so.12.1       /home/admin/oceanbase/lib
cp libociei.so           /home/admin/oceanbase/lib
cp libocijdbc12.so       /home/admin/oceanbase/lib
cp libons.so             /home/admin/oceanbase/lib
cp liboramysql12.so      /home/admin/oceanbase/lib
```

**Expected result:**

```
/home/admin/oceanbase/lib/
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

### Step 2.4: Create the `libclntsh.so` Symbolic Link

OceanBase loads the library under the exact name `libclntsh.so`, which does not exist in the package. Create a symbolic link pointing to `libclntsh.so.12.1`:

```bash
cd /home/admin/oceanbase/lib
ln -s libclntsh.so.12.1 libclntsh.so
```

* **Verification:** Run `ls -l libclntsh.so` — it should show `libclntsh.so -> libclntsh.so.12.1`.

---

## 3. Verify the Installation

### Step 3.1: Check Library Dependencies

In the OceanBase `lib` directory, confirm that every dependency of `libclntsh.so` resolves (no `not found` entries):

```bash
cd /home/admin/oceanbase/lib
ldd libclntsh.so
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
| `libclntsh.so` fails to load / DBLink errors | Symbolic link missing | Recheck section 2.4 |
| `ldd libclntsh.so` shows `not found` | Missing OS-level dependency | Install the missing OS package (e.g. `libaio`) |
| `observer` process crashes after OCI setup | Wrong OCI version or mixed `.so` files from multiple versions | Use only the package matching your OceanBase version and platform, and do not mix `.so` files from different versions |
| Works on one node but not another | OCI configured on some nodes only | Apply the configuration to **all** OBServer nodes |

---

## 6. Summary Cheat Sheet

| Task | Command |
| :--- | :--- |
| Extract OCI | `cd /tmp && unzip instantclient-basic-linux.x64-12.2.0.1.0d.zip` |
| Copy libraries | `cp /tmp/instantclient_12_2/*.so* /home/admin/oceanbase/lib` (ten `.so` files) |
| Required entry point | `ln -s libclntsh.so.12.1 libclntsh.so` (inside `/home/admin/oceanbase/lib`) |
| Verify dependencies | `ldd libclntsh.so` |

---

## References

- [OceanBase Documentation — Install and configure OCI (Chinese)](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000001430988)
- [OceanBase OCP Documentation — Install and configure OCI (English)](https://en.oceanbase.com/docs/common-ocp-10000000004076084)
- [Oracle — Installing Oracle Instant Client](https://docs.oracle.com/en/database/oracle/oracle-database/19/lacli/installing-oracle-instant-client.html)
