# Netcat Networking & File Transfer Lab

A hands-on cybersecurity networking lab demonstrating the use of **Netcat (nc)** for TCP connections, listener configuration, bind-shell concepts, and cross-platform file transfer between **Kali Linux and Windows**.

## 📌 Project Overview

This lab focuses on understanding how Netcat can be used as a lightweight networking utility to:

- Create TCP listeners and client connections
- Understand bind-shell concepts and the `-e` option
- Transfer files between Linux and Windows using raw TCP
- Work with shell input/output redirection
- Troubleshoot cross-platform command execution
- Verify transferred data for integrity

The lab was performed using a **Kali Linux VM and Windows 10 host** on a shared local network. :contentReference[oaicite:1]{index=1}

## 🛠️ Technologies & Tools

- Kali Linux
- Windows 10
- Netcat (nc)
- VirtualBox
- TCP/IP Networking
- Linux Terminal
- Windows CMD

## 🔬 Lab Tasks

### 1. Bind Shell Experiment

I tested Netcat's `-e` option to understand how it binds a command interpreter to a listening TCP port.

```bash
nc -lvp 2211 -e cmd.exe
