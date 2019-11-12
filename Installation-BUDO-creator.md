# BUDO Creator

The BUDO Creator allows every user to use the BUDO schema. Here currently existing data points can be renamed or newly created. Before we explain the exact use of the BUDO Creator, we show how the BUDO tool works and how it should be set up before the first use.

The BUDO Creator establishes a database connection that loads the current version of the existing vocabulary. This requires the use of VBA macros. If these are blocked in your organization, only limited usage is possible. In the following, we show the individual steps, which are necessary for the usage of the tool.

## Step 1: Download BUDO Creator
You can download the BUDO Creator Repository via GIT (e.g. with [TortoiseGit](https://tortoisegit.org/)) or as ZIP.

![Download tool with Click on "Clone or download"](./Resources/Images/Download_1.png)

## Step 2: Download MySQL ODBC driver

We use MySQL as database. Download the [MySQL ODBC 5.1 Driver ](https://dev.mysql.com/downloads/connector/odbc/)(IMPORTANT: use 32-bit version, even on a 64-bit operating system). The installation may require a restart.

Install and start the ODBC data source administrator (32-bit version!).

![start the ODBC data source administrator](./Resources/Images/MySQL_1.PNG)

## Step 3: Set database DSN

Use the following connection parameters:

* Data Source Name: BUDO
* port: 3306
* database: budo_schema

The exact server, user and password data can be requested from the [BUDO Schema team](mailto:info@budo-schema.de). You will receive access as soon as possible.

![Connection configuration](./Resources/Images/MySQL_2.PNG)

## Step 4: Set up SSL connection

An SSL connection must be set up to ensure secure data transmission. A .pem file with the corresponding key can be found [here](./Resources/SSL/SSL.pem).

The certificate must be stored locally in a `.pem` file.

Under `details` the setting for the `SSL` key can be selected. The path of the SSL file can then be selected under `SSL Certificate Authority`.

The connection can be tested under `Test`. If the test is successful, a window appears with `Connection successful`.

![Connection configuration](./Resources/Images/MySQL_3.PNG)

## Step 5: Initialize BUDO Creator

[Intialization BUDO Creator](./usage_budo_creator.md)