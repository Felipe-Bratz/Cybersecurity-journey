# Gobuster - Essential Commands & Summary

## What it is
Gobuster is a tool used to brute-force:
- Directories and files on web servers (dir mode)
- DNS subdomains (dns mode)
- Virtual hosts (vhost mode)

## Installation
sudo apt install gobuster

## General Flags (Common to All Modes)
-u   Target URL (e.g., http://10.10.10.10)
-w   Path to wordlist (e.g., /usr/share/wordlists/dirb/common.txt)
-x   File extensions (e.g., -x php,html,txt)
-o   Output file to save results
-t   Number of threads (default: 10)
-k   Skip SSL certificate verification

## Mode: dir (Directory/File Bruteforce)
gobuster dir -u http://<IP> -w /path/to/wordlist
gobuster dir -u http://<IP> -w /path/to/wordlist -x php,html,txt
gobuster dir -u http://<IP> -w /path/to/wordlist -s 200,302
gobuster dir -u http://<IP> -w /path/to/wordlist -b 404,403
gobuster dir -u http://<IP> -w /path/to/wordlist -o results.txt

## Mode: dns (Subdomain Bruteforce)
gobuster dns -d example.thm -w /path/to/wordlist
gobuster dns -d example.thm -w /path/to/wordlist -r <DNS_SERVER_IP>

## Mode: vhost (Virtual Host Bruteforce)
gobuster vhost -u http://<IP> -w /path/to/wordlist --domain example.thm --append-domain
gobuster vhost -u http://<IP> -w /path/to/wordlist --domain example.thm --append-domain --exclude-length 250-320

## Common Wordlist Paths
/usr/share/wordlists/dirb/common.txt
/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
/usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt

## Quick Test with Small Wordlist
head -100 /usr/share/wordlists/dirb/common.txt > small.txt
gobuster dir -u http://<IP> -w small.txt

## Help Commands
gobuster --help
gobuster dir --help
gobuster dns --help
gobuster vhost --help

## Example Workflow (THM-style)
gobuster dir -u http://10.66.146.22 -w /usr/share/wordlists/dirb/common.txt

gobuster dns -d offensivetools.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -r 10.66.146.22

gobuster vhost -u http://10.66.146.22 -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --domain offensivetools.thm --append-domain --exclude-length 250-320
