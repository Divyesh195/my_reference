# WSL

### 1. Basic Commands

```
wsl --version
wsl --status
wsl --list --all --verbose
wsl --shutdown
```

### 2. Install a specific distribution
```
wsl --install -d <DistroName>
```
Ex. Ubuntu-22.04

### 3. Start/stop a specific distribution
```
wsl -d <Distro>
wsl --terminate <Distro>
```