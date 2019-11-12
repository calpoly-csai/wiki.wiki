## Introduction
The [NIMBUS Voice Assistant][1] is a [_data-intensive application_][2] and thus needs a reliable, scalable, and maintainable system for storing and retrieving data. A relational database like MySQL is a good choice for NIMBUS because 
1. MySQL is taught to Cal Poly Computer Science students in [CSC 365][3]
2. MySQL is reportedly [used by large software companies][4], which suggests it is reliable, scalable, and maintainable
3. MySQL's relational model of storing data allows it to represent the relations between relevant objects. [See the database schema][5]
    * (e.g., Dr. Khosmood's entry in the Professors table might have a relation to many entries in the Courses table and vice-versa. This is known as a _many-to-many_ relation.)

**This tutorial will guide you through the steps to install and setup a MySQL 5.7 database on Ubuntu 18.04 and Python 3.6 with Google Cloud Platform (GCP).**

> If the CSAI club chooses to use a different cloud infrastructure platform (e.g., AWS or even Cal Poly's servers), then many of the Ubuntu steps should still apply.
 
> Why Ubuntu? It's a popular Linux distribution with which many people are familiar. 

> **Note:** that the Cal Poly Computer Science Lab (CSL) servers use CentOS, thus some terminal commands may differ in that case.

## Prerequisites
- [ ] [A Google Cloud Platform (GCP) account][6] _and about $5 to spare_
- [ ] An internet connection

## Instructions
### Step 1 - Create a Virtual Machine on GCP
> **Note:** If you already have an _Ubuntu 18.04_ server prepared, then you can skip this step.

### Step 2 - Install and Setup MySQL 5.7

### Step 3 - Install and Setup Python 3.6


[//]: LINKS
[1]: https://github.com/calpoly-csai/CSAI_Voice_Assistant
[2]: https://dataintensive.net
[3]: http://catalog.calpoly.edu/coursesaz/csc/
[4]: https://stackshare.io/mysql
[5]: https://github.com/calpoly-csai/api/blob/master/sql/csai_nov_8_2019_create_script.sql
[6]: https://cloud.google.com