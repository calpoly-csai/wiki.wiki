Author: [@mfekadu]


***


## Introduction
The [NIMBUS Voice Assistant][1] is a [_data-intensive application_][2] and thus needs a reliable, scalable, and maintainable system for storing and retrieving data. A relational database like MySQL is a good choice for NIMBUS because 
1. MySQL is taught to Cal Poly Computer Science students in [CSC 365][3]
2. MySQL is reportedly [used by large software companies][4], which suggests it is reliable, scalable, and maintainable
3. MySQL's relational model of storing data allows it to represent the relations between relevant objects. [See the database schema][5]
    * (e.g., Dr. Khosmood's entry in the Professors table might have a relation to many entries in the Courses table and vice-versa. This is known as a _many-to-many_ relation.)

**This tutorial guides you through the steps to install and set up a MySQL 5.7 database on Ubuntu 18.04 and Python 3.6 with Google Cloud Platform (GCP).**

> If in the future, the CSAI club chooses to use a different cloud infrastructure platform (e.g., AWS or even Cal Poly's servers), then many of the Ubuntu steps should still apply.
 
> Why Ubuntu? Ubuntu is a widely used Linux distribution with which many people are familiar. 

> **Note:** that the Cal Poly Computer Science Lab (CSL) servers use CentOS, thus some terminal commands may differ in that case.




***




## Prerequisites
- [ ] [A Google Cloud Platform (GCP) account][6] _and about $5 to spare_
- [ ] An internet connection




***




## Instructions
### Step 1 - Add your SSH Key to GCP
> **Note:** If you already have an _Ubuntu 18.04_ server prepared, then you can skip to [Step 4][9].

1. [**Go to** your GCP console][7]
2. **Click** the hamburger icon on the top-left side
3. **Scroll then hover** over _Compute Engine_
4. **Choose** _Metadata_ from the dropdown menu
5. **Click** _SSH Keys_ at the top
6. **Click** _Edit_
7. **Click** _Add item_ 
8. **Paste** your SSH public key into the box provided

> **_On macOS_** you can run **`pbcopy < ~/.ssh/id_rsa.pub`** in your terminal to copy your public key into your clipboard.

> **_On Linux/macOS_** you can run **`cat ~/.ssh/id_rsa.pub`** in your terminal and then CTRL+C the output

> **_On Windows_** ... good luck, fam. Honestly, if you know a good tip to place here, then [**please update this wiki**][8]

9. **Notice** the text that appears on the left side of the public key textbox. That will be your `username` for the server. 

> **_Example:_** `ssh username@IP_ADDRESS`




***




### Step 2 - Set Up a Firewall Rule to Allow Traffic on the MySQL Port With GCP
> **_Important_:** This step is necessary if you want to connect to the database remotely

10. [**Go to** your GCP console][7]
11. **Click** the hamburger icon on the top-left side
12. **Scroll then hover** over _VPC network_
13. **Choose** _Firewall rules_ from the dropdown menu
14. **Click** _Create Firewall Rule_
15. **Name it** `mysql-remote-access`
> **_Optional description:_** _allow incoming traffic on port 3306 for a MySQL server_
16. **Type** `mysql-server` in the _Target tags_ textbox
17. **Type** `0.0.0.0/0` in the _Source IP ranges_ textbox
> _**Note:**_ this means "_allow all IP addresses_"
18. **Check** `tcp` 
19. **Type** `3306` in the textbox next to `tcp`
20. **Click** _Create_




***




### Step 3 - Create a Virtual Machine on GCP

21. [**Go to** your GCP console][7]
22. **Click** the hamburger icon on the top-left side
23. **Scroll then hover** over _Compute Engine_
24. **Choose** _VM instances_ from the dropdown menu
25. **Click** _Create instance_
26. **Choose** the _Region_ closest to you 

> `us-west2 (Los Angeles)` is closest to Cal Poly

27. **Choose** a reasonable _Machine Type_

> `f1-micro (1 vCPU, 614 MB memory)` is cheap and ideal for testing or even a small scale production

28. **Notice** that the _monthly estimate_ should be around $5 now with `f1-micro`

29. **Choose** a _Boot Disk_ with an _**Ubuntu 18.04 LTS**_ image and a _Boot disk type_ of _**SSD persistent disk, 10 GB**_ 

30. **Check** `Allow HTTP traffic` and `Allow HTTPS traffic` under _Firewall_

31. **Expand** The "_Management, security, disks, networking, sole tenancy_" section

32. **Click** _Networking_

33. **Type** `mysql-server` into the _Networking tags_ textbox

34. **Click** _Create_




***




### Step 4 - Install and Set Up `MySQL 5.7`

1. **SSH** into your server

> **For GCP** Either use the below command or click _SSH_ in the VM instances console page. 

```bash
ssh <username_from_public_key>@<External_IP_from_console_VM_instances>
```

2. **Update**, as always before installing packages
```bash
sudo apt-get update
```

3. **Install** `mysql`

> **_Note:_** the `-y` flag will say "_yes_" to all prompts

```bash
sudo apt-get -y install mysql-server
```

4. **Set Up** security on `mysql`.

> **Say _yes_ to everything** when prompted

> **Choose** _level 2_ for _STRONG_ password

> **_Note:_** A strong password might look like `StrongPassword1234*` but choose something _stronger_

```bash
sudo mysql_secure_installation
```

5. Try to **_connect locally_**

```bash
sudo mysql -u root -p
```

And it should work as expected

```mysql
mysql> create database dev;
Query OK, 1 row affected (0.00 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------|
| information_schema |
| dev                |
| mysql              |
| performance_schema |
| sys                |
---------------------+
5 rows in set (0.00 sec)

mysql> exit
Bye
```



***





### Step 5 - Edit `MySQL` configurations to allow remote access

1. **Edit** the configuration file

```bash
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```

**Find the line that looks like:**

[](https://stackoverflow.com/questions/11509830/how-to-add-color-to-githubs-readme-md-file)

```diff
- bind-address = 127.0.0.1
```

**Change that to:**
```diff
+ bind-address = 0.0.0.0
```


2. **Restart** the MySQL service

```bash
sudo systemctl restart mysql
```

3. **Connect** to mysql again


```bash
sudo mysql -u root -p
```


4. **Create** a `newuser` with _permission_ to _access remotely_

> **_Note:_** You can discover your `<PUBLIC_IP>` by [Googling "what's my IP?"][11]

> _Optionally_ if you're feeling really daring with your security [try the `%` wildcard in place of `<PUBLIC_IP>`][12]

> **_Note:_** A strong password might look like `StrongPassword1234*` but choose something _stronger_

```mysql
CREATE USER 'newuser'@'<PUBLIC_IP>' IDENTIFIED BY '<STRONG_PASSWORD>';
```

5. **Grant** _full freedom_ to `newuser`

> **_`Important`:_** [Read this article][13] and [read the MySQL docs][14] for more details on `GRANT` and the related _security risks_ of the following command. 

```mysql
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'<PUBLIC_IP>';
```

6. Try to **connect from your local machine**

```bash
mysql -u newuser -h <DATABASE_SERVER_IP> -p
```




***




### Step 6 - Install and Set Up `Python 3.6` and `pip3`

1. **Install** `pip3`

> **_Note:_** the `-y` flag will say "_yes_" to all prompts

```bash
sudo apt -y install python3-pip
```

2. **Optionally** set up an alias for `pip` and `python` to the right commands
```bash
echo "" >> .bashrc
echo "alias pip=\"pip3\"" >> .bashrc
echo "" >> .bashrc
echo "alias python=\"python3\"" >> .bashrc
echo "" >> .bashrc
source .bashrc
```

3. **Check** that you have the right version

```bash
$ python --version
Python 3.6.8
```

```bash
$ pip --version
pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)
```

4. **Optionally** install `python3-venv`
```bash
sudo apt-get -y install python3-venv
```




***




## Conclusion

Now you have everything you need to [**develop or deploy the CSAI Voice Assistant backend**][10]. 

Happy hacking 😄 

[//]: LINKS
[1]: https://github.com/calpoly-csai/CSAI_Voice_Assistant
[2]: https://dataintensive.net
[3]: http://catalog.calpoly.edu/coursesaz/csc/
[4]: https://stackshare.io/mysql
[5]: https://github.com/calpoly-csai/api/blob/master/sql/csai_nov_8_2019_create_script.sql
[6]: https://cloud.google.com
[7]: http://console.cloud.google.com/
[8]: https://github.com/calpoly-csai/wiki/wiki/How-To-Install-and-Set-Up-a-Remote-MySQL-5.7-Database-and-Python-3.6-on-Ubuntu-18.04-with-Google-Cloud-Platform/_edit
[9]: #step-4---install-and-set-up-mysql-57
[10]: https://github.com/calpoly-csai/api
[11]: https://www.google.com/search?q=what+is+my+ip
[@mfekadu]: https://github.com/mfekadu
[12]: https://stackoverflow.com/questions/8348506/grant-remote-access-of-mysql-database-from-any-ip-address
[13]: https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql
[14]: https://dev.mysql.com/doc/refman/5.7/en/grant.html