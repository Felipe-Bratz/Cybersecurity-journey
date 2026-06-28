# Linux - Essential Commands

## What it is
Linux is a command-line operating system widely used in cybersecurity for reconnaissance, privilege escalation, and post-exploitation tasks. Mastering these commands is essential for CTFs and real-world assessments.

## Essential Commands

### File and Directory Management
ls -la                     # List all files with details
cd /path                   # Change directory
pwd                        # Show current directory
mkdir folder               # Create a new folder
touch file.txt             # Create an empty file
cp source destination      # Copy file or folder
mv source destination      # Move or rename file
rm file                    # Remove file
rm -rf folder              # Remove folder and its contents (forcefully)

### File Viewing and Editing
cat file.txt               # View entire file
less file.txt              # View file page by page
head -n 10 file.txt        # View first 10 lines
tail -n 10 file.txt        # View last 10 lines
nano file.txt              # Simple text editor
vim file.txt               # Advanced text editor

### Permissions
chmod 755 script.sh        # Owner: rwx, Group: r-x, Others: r-x
chmod +x script.sh         # Make file executable
chown user:group file.txt  # Change owner and group

### Search and Filter
find / -name "file.txt" 2>/dev/null       # Search for a file
grep "text" file.txt                      # Search inside a file
grep -r "password" /home/ 2>/dev/null     # Recursive search
ps aux | grep process_name                # Search for a running process

### Networking
ip a                                   # Show IP addresses
ping 8.8.8.8                           # Test connectivity
curl http://example.com                # Make HTTP request
wget http://example.com/file.zip       # Download a file

### System Info
whoami                         # Current user
id                             # User ID and groups
uname -a                       # System information
cat /etc/os-release            # OS version
history                        # Show command history

### Privilege Escalation (Common Checks)
sudo -l                        # List sudo privileges for current user
find / -perm -4000 2>/dev/null # Find SUID binaries
cat /etc/passwd                # List all users
cat /etc/shadow                # List password hashes (requires root)

### Process Management
ps aux                         # List all running processes
kill -9 [PID]                  # Force kill a process by PID
top                            # Real-time process monitor
htop                           # Better interactive process viewer (if installed)

### Compression and Archives
tar -czf archive.tar.gz folder/        # Create .tar.gz archive
tar -xzf archive.tar.gz                # Extract .tar.gz archive
unzip file.zip                         # Extract .zip file
zip -r archive.zip folder/             # Create .zip archive

## Example Workflow (Searching for a file)
```bash
find / -name "flag.txt" 2>/dev/null
grep -r "password" /etc/ 2>/dev/null
cat /home/user/flag.txt
