# Deliverable 2
## 1. What are the server hardware specifications (virtual machine settings)?
![vm](./Deliverable_2/vmsettings.png)

## 2. What is the Debian Login Screen?
![debian](./Deliverable_2/debian.png)

## 3. What is the IP address of your Debian Server Virtual Machine? 
* The command is: `hostname -I` which prints the **IP address** of our Debian server. 
![ip addr](./Deliverable_2/ipaddress.png)

## 4. How do you work with the Firewall in Debian? **(Type and explain what each command does)**

### ufw
* **Description**: `ufw` stands for **Uncomplicated Firewall**. It is the tool we use in Debian to control which network traffic is allowed to reach our server.
* **Formula**/**Syntax**: `sudo` + `ufw` + `option` + `argument` 
* **Examples**:
  * How do you check if the Firewall is running?
    * By using the command `sudo ufw status`. It tells us if the firewall is **active** or **inactive** and it lists the rules that are allowed.
  * How do you disable the Firewall?
    * By using the command `sudo ufw disable`. This turns the firewall **off**.
  * How do you add Apache to the Firewall?
    * By using the command `sudo ufw allow "WWW Full"`. This allows web traffic on **port 80** (HTTP) and **port 443** (HTTPS) through the firewall.

## 5. What different commands do we use to work with Apache? **(Type the command and include a screenshot!)**

**1.  What is the command you use to check if Apache is running?**
* The command is: `systemctl status apache2`. It shows us the status of the **Apache** service. If we see **active (running)** then Apache is running.
![ans1](./Deliverable_2/ans1.png)

**2.  What is the command you use to stop Apache?**
* The command is: `sudo systemctl stop apache2`. It **stops** the Apache service which means the website stops responding.
![ans2](./Deliverable_2/ans2.png)

**3.  What is the command you use to restart Apache?**
* The command is: `sudo systemctl restart apache2`. It **stops** Apache and then **starts** it again. We use it after changing a configuration file so the changes take effect.
![ans3](./Deliverable_2/ans3.png)

**4.  What is the command used to test Apache configuration?**
* The command is: `sudo apache2ctl configtest`. It checks the configuration files for mistakes and prints **Syntax OK** if there are none.
![ans4](./Deliverable_2/ans4.png)

**5.  What is the command used to check the installed version of Apache?**
* The command is: `sudo apache2 -v`. It prints the **version** of Apache that is installed. We need `sudo` because the `apache2` program is stored in `/usr/sbin` which is not in the path of a regular user in Debian.
![ans5](./Deliverable_2/ans5.png)

**6.  What are some common configuration files for Apache?**
* The command is: `ls /etc/apache2`. It lists the Apache configuration directory. Some common configuration files are **apache2.conf** which is the main configuration file, **ports.conf** which tells Apache which ports to listen on, and **sites-available/000-default.conf** which has the settings of the default website.
![ans6](./Deliverable_2/ans6.png)

**7.  Where does Apache store logs?**
* The command is: `sudo ls /var/log/apache2`. Apache stores its logs in the **/var/log/apache2** directory. First we have **access.log** which records every request made to the server and lastly we have **error.log** which records the errors. We need `sudo` because regular users are not allowed to open this directory.
![ans7](./Deliverable_2/ans7.png)

**8.  What are some basic commands we can use to review logs?**
* The command is: `sudo tail -n 10 /var/log/apache2/access.log`. It shows the **last 10 lines** of the access log.
![ans8](./Deliverable_2/ans8.png)