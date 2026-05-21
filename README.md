# guvi-task-
# Networking and Server Monitoring Task

## Task 1

### Find IP Address
Command used:

```bash
nslookup guvi.in
```

### Check CPU and Memory

```bash
systeminfo | findstr /C:"Total Physical Memory"
wmic cpu get name
```

### Test Connectivity

```bash
ping guvi.in
```

---

## Task 2

### Check Port 9000

```bash
telnet guvi.com 9000
```

OR

```bash
nc -zv guvi.com 9000
```
