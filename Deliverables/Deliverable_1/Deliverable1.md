# Deliverable 1

## Questions

### 1. What is a web server? (In the context of software Ex. Apache)

A **web server** is software that waits for requests from web browsers and sends back the files they ask for, such as HTML pages, CSS files, and images. It communicates using the **HTTP** and **HTTPS** protocols. For example, when you visit a website, your browser asks the web server for a page and the server sends it back. The term can also describe the physical or virtual computer that runs this software.

### 2. What are some different web server applications?

#### Application 1: Apache HTTP Server

**Apache HTTP Server** is a free, open-source web server maintained by the Apache Software Foundation. The project began in 1995 and it is one of the most widely used web servers in the world. It is the web server we use in this project.

* Website: [Apache HTTP Server](https://httpd.apache.org)
* Download: [httpd.apache.org/download.cgi](https://httpd.apache.org/download.cgi)
* Available for: Linux, other Unix systems, and Windows (Windows builds come from third-party vendors)
* Latest Version: 2.4.69 (released 2026-10-01)

#### Application 2: Nginx

**Nginx** is a free, open-source web server that is also widely used as a reverse proxy and load balancer. It is known for handling a large number of connections efficiently.

| Website                         | Download                                                | Availability                     | Latest version                          | 
| ------------------------------- | ------------------------------------------------------- | -------------------------------- | --------------------------------------  |
| [Nginx](https://nginx.org)      | [nginx.org/en/download.html](https://nginx.org/en/download.html) | Linux, FreeBSD, Windows | 1.30.7 (stable), 1.31.9 (mainline)      |

#### Application 3: Microsoft IIS

**Internet Information Services (IIS)** is the web server built into Microsoft Windows. It hosts websites and web applications and is managed with the Windows Server tools.

* Website: [Microsoft IIS](https://learn.microsoft.com/iis)
* Download: IIS is not downloaded separately. It is turned on as a Windows feature and developers can download the lightweight [IIS 10.0 Express](https://www.microsoft.com/download/details.aspx?id=48264).
* Available for: Windows only (Windows Server 2016 and later, Windows 10, and Windows 11)
* Latest Version: IIS 10.0 (it is updated together with Windows)

### 3. What is virtualization?

**Virtualization** is a technology that lets one physical computer run several isolated "virtual" computers at the same time. Special software divides the real hardware (CPU, memory, and storage) among them. It allows people to test other operating systems without buying another computer.

### 4. What is virtualbox?

**VirtualBox** is free virtualization software from Oracle. It runs on Windows, macOS, and Linux and lets you create and run virtual machines on your own computer. In this class it is the **hypervisor** that runs our Debian virtual machine.

### 5. What is a virtual machine?

A **virtual machine (VM)** is a software-based computer that behaves like a real one. It has its own virtual CPU, memory, disk, and network card, and it runs its own operating system. A VM is isolated from the rest of the computer, and it is stored as files, which makes it easy to back up with a **snapshot**.

### 6. In the context of virtualization, what does host machine and guest machine mean?

* **Host Machine:** The real, physical computer, along with its operating system, that runs the virtualization software. In this class it is your Windows or macOS computer running VirtualBox.

* **Guest Machine:** The virtual machine, and the operating system running inside it. In this class it is the Debian 13 virtual machine.

### 7. What is Debian?

**Debian** is a free and open-source **Linux distribution** developed by a worldwide community of volunteers. It is well known for being stable and reliable, and it is the base of other distributions such as Ubuntu. This project uses **Debian 13**.

### 8. What is a firewall?

A **firewall** is a security tool that monitors network traffic and decides what to allow or block based on a set of rules. It protects a computer by only letting in the connections you approve. On Debian, a simple firewall tool is **UFW** (Uncomplicated Firewall).

### 9. What is SSH?

**SSH (Secure Shell)** is a protocol for logging in to another computer and running commands on it over the network. All of the traffic is **encrypted**, so passwords and commands cannot easily be read by others. SSH uses **port 22** by default.

### 10. What is an IP Address?

An **IP address** is a number that identifies a device on a network, much like a street address identifies a house. It allows other devices to find it and send data to it. An IPv4 address has four numbers from 0 to 255, such as `192.168.1.25`.

### 11. What is a network mask?

A **network mask** (also called a **subnet mask**) tells a device which part of an IP address identifies the **network** and which part identifies the **device** on that network. For example, `255.255.255.0` (also written `/24`) means the first three numbers are the network and the last number is the device. Devices use it to decide whether another address is on the same local network.

### 12. What is a port? (in the context of networking/computers)

A **port** is a number from 0 to 65535 that identifies a specific service or application on a computer. The IP address finds the computer, and the port finds the right program on it. Common examples:

| Port  | Service            |
| ----- | ------------------ |
| `22`  | SSH                |
| `80`  | HTTP (web)         |
| `443` | HTTPS (secure web) |

### 13. What is port forwarding?

**Port forwarding** is a rule that sends network traffic arriving at one port on a machine to a different port, often on a different machine. In this project, VirtualBox can forward port `8080` on the host to port `80` on the Debian virtual machine. That lets us open `http://localhost:8080` in the host's browser and reach the Apache server running inside the VM.

### 14. What is localhost? (in the context of networking/computers)

**localhost** is a special name that always means "this computer." When you use it, the request never leaves your machine. Developers use it to test websites and services locally.

### 15. What does this ip address represent 127.0.0.1?

`127.0.0.1` is the **loopback address**, and it is the IP address that `localhost` points to. Traffic sent to it loops back to the same computer and does not travel over the network.

### 16. What is Git?

**Git** is a **version control system** that tracks changes to files over time. It lets you save snapshots of your work, go back to earlier versions, and collaborate with other people. Git runs locally on your computer. The commands we use most are:

```bash
git clone    # download a repository
git pull     # get the latest changes
git add .    # track changes
git commit   # save a snapshot
git push     # send changes to GitHub
```

### 17. What is GitHub?

**GitHub** is a website that hosts Git repositories online. It stores a copy of your project in the cloud as a backup and makes it easy to share and collaborate. **Git** is the tool that tracks changes, and **GitHub** is the service that stores those repositories online.

## Concepts I did not understand

* **Systemctl**: A command used on Debian to manage services. It can start, stop, restart, and check the status of services such as Apache (for example, `systemctl status apache2`).
* **Scp**: Short for secure copy. It copies files between two computers over an SSH connection (for example, `scp file.txt user@server:/home/user/`).