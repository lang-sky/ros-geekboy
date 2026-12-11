# ROS 2 Humble + Gazebo (Fortress & Classic) + MoveIt 2: offline bundle

For **Ubuntu 22.04 (jammy), amd64**. The target machine needs **no internet access**.

## What's in this folder

This folder holds one archive, split into 21 parts of at most 64 MiB each (1.35 GB in total). Every part is under
GitHub's 100 MB file limit:

| File | Purpose |
|---|---|
| `ros2-humble-offline-jammy-amd64.tar.gz.part-000` … `part-020` | The archive, split into parts. They only work joined together, in order |
| `SHA256SUMS` | Checksums for verifying that every part was copied intact |
| `README.md` | This file |

## Steps

### 1. Copy the whole folder to the offline machine

Copy **all** parts plus `SHA256SUMS`. The archive can't be extracted if any part is missing.

### 2. Check that the parts arrived intact

Open a terminal in this folder and run:

```bash
sha256sum -c SHA256SUMS
```

Every line must end in `OK`. If a part shows `FAILED` or is missing, copy that part again.

### 3. Join the parts and extract them

Needs about 1.3 GB free.

```bash
cat ros2-humble-offline-jammy-amd64.tar.gz.part-* | tar -xzf -
```

The shell expands `part-*` in order (`000`, `001`, `002`, …).

Optional: to get a single archive file instead, run:

```bash
cat ros2-humble-offline-jammy-amd64.tar.gz.part-* > ros2-humble-offline-jammy-amd64.tar.gz
```

### 4. Install (offline)

Needs about 6.5 GB free: about 2 GB in `/opt/ros2-humble-offline` and about 4.5 GB of installed packages.

```bash
cd ros2-humble-offline && sudo ./install.sh
```

### 5. Run the self-test

Open a **new** terminal, then run:

```bash
/opt/ros2-humble-offline/verify.sh
```

It should end with `Summary: 11 passed, 0 failed`.

After a successful install you can delete these parts and the extracted `ros2-humble-offline` folder.

## Full documentation

`ros2-humble-offline/README.md` (available after step 3) explains how to run ROS 2, Gazebo and MoveIt offline,
install options, troubleshooting, and how to uninstall.
