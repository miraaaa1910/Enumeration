# Enumeration
Lab 8 Vulnerability Analysis

Running enum4linux, which identifies the NetBIOS name METASPLOITABLE and confirms the system allows "null sessions" (logins with no username or password).

<img width="912" height="679" alt="Screenshot 2026-05-08 142441" src="https://github.com/user-attachments/assets/88b16d83-6ef9-4d81-aea0-3e2ea99662f9" />

A standard ICMP ping test confirming that the target host 10.0.2.3 is alive and responding with low latency.

<img width="527" height="140" alt="Screenshot 2026-05-08 142508" src="https://github.com/user-attachments/assets/2f36548e-10df-460c-af77-73358472611d" />

Interaction with the SMTP service (port 25), using the VRFY command to confirm that the user "root" exists on the system.

<img width="452" height="141" alt="Screenshot 2026-05-08 142616" src="https://github.com/user-attachments/assets/4db1c582-75bb-4ca3-8d06-d17eec3ebe2a" />

Using Netcat (nc) to connect to port 21, confirming the service banner is indeed vsFTPd 2.3.4 (a version famous for a built-in backdoor).

<img width="281" height="78" alt="Screenshot 2026-05-08 142642" src="https://github.com/user-attachments/assets/267a1e6b-f935-4a61-ae15-cfa389ca55a3" />

Successful connection to the target host. Output shows multiple open RPC programs, including NFS and mountd, indicating potential file-sharing vulnerabilities

<img width="348" height="418" alt="Screenshot 2026-05-08 142803" src="https://github.com/user-attachments/assets/1bcc14b9-9996-4297-b41c-c21a8a4fdb26" />

A fast Nmap scan (nmap -F) showing a wide array of open ports including FTP (21), SSH (22), Telnet (23), HTTP (80), and several RPC/database services.

<img width="686" height="592" alt="Screenshot 2026-05-08 140907" src="https://github.com/user-attachments/assets/ba17cb27-640f-44c5-9d42-32a1f8521a05" />

A service version detection scan (nmap -sV) revealing specific software versions, such as vsftpd 2.3.4, Apache 2.2.8, and UnrealIRCd.

<img width="925" height="715" alt="Screenshot 2026-05-08 141014" src="https://github.com/user-attachments/assets/0cef8ef6-2aab-4541-86fd-62810455ddb1" />

An OS detection scan (nmap -O) identifying the target as a Linux machine, likely running a kernel between versions 2.6.9 and 2.6.33.

<img width="940" height="720" alt="Screenshot 2026-05-08 141133" src="https://github.com/user-attachments/assets/4fb154fa-8351-45f4-bf9c-300c5df3999a" />

A successful anonymous FTP login attempt, showing the server allows access without a unique user password.

<img width="323" height="195" alt="Screenshot 2026-05-08 142302" src="https://github.com/user-attachments/assets/f2ebe0f3-a285-4133-93ba-aa033da17a50" />

Using showmount -e to list NFS exports, revealing that the entire root directory (/) is exported and accessible to everyone (*).

<img width="242" height="83" alt="Screenshot 2026-05-08 142324" src="https://github.com/user-attachments/assets/2d655fe7-8f13-4087-9350-3a3877cc7738" />

