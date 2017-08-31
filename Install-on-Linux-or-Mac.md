Learn how to install HSSPM on a Mac or Linux from YouTube:
 
[![How to Install](https://github.com/KunYang99/images/blob/master/youtube_install_mac.png)](https://youtu.be/RvSlEvd2HqE)

## Instructions:

1. install Ruby and MySQL, and start MySQL server
   * [how to install Ruby](https://www.ruby-lang.org/en/documentation/installation/)
   * [how to install MySQL](https://dev.mysql.com/doc/refman/5.7/en/installing.html)
2. `git clone https://github.com/KunYang99/HSSPM.git`
3. create MySQL database and load default data (e.g. ~/databases/HSSPM/dumps/seed.sql)
   You can use [Sequel Pro](https://sequelpro.com), [MySQL Workbench](https://dev.mysql.com/doc/workbench/en/), or [command-line](https://dev.mysql.com/doc/refman/5.5/en/creating-database.html) to manage MySQL databases and tables
4. go to HSSPM folder, for example: `cd ~/databases/HSSPM`
5. `bundle install`
6. create config/database.yml to link HSSPM to MySQL database. An example of database.yml
```
  development:
     adapter: mysql2
     encoding: utf8
     reconnect: false
     database: hsspm_dev
     pool: 5
     username: root
     password: root
     hostname: localhost
     socket: /tmp/mysql.sock
```  
7. `rails s puma`
8. Congrats, your own HSSPM system is online: [http://localhost:3000](http://localhost:3000). You will see a page like this:
[[https://github.com/windMe99/images/blob/master/login.png]]
9. The default username and password for administrator is root:root. You can change the password via "Manage Your Account" or "Administration Portal". 
10. Now you are ready to use HSSPM to manage your own data.  

## Important
If it is the first time that you install HSSPM on the computer or the address of HSSPM is changed, you need to update reCAPTCHA settings. To set up reCAPTCHA:

   * Go to: [https://www.google.com/recaptcha/admin#list](https://www.google.com/recaptcha/admin#list)
   * Register new site follow instructions on the page. When choosing the type of reCAPTCHA, select reCAPTCHA V2 (validate users with the "I am not a robot" checkbox)
   * After registration, you will get the new key and secret
   * Update environment variables. Add or update the following two lines in ~/.bashrc:
     
     ```
     export reCAPTCHA_key="YOUR_KEY"

     export reCAPTCHA_secret="YOUR_SECRET"
     ```    

   * reload configuration: `source ~/.bashrc`
   * start or restart HSSPM

Learn how to set up reCAPTCHA from YouTube:
[![How to set up reCAPTCHA for HSSPM](https://github.com/KunYang99/images/blob/master/youtube_reCAPTCHA.png)](https://youtu.be/KOJF07Xob0s)