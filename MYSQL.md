Setup
Kör
`sudo mysql -u root`
 
   För att göra ny användare

`GRANT ALL PRIVILEGES ON *.* TO 'username'@'localhost' IDENTIFIED BY 'password';`

   För att kolla vilka användare som finns
`SELECT DISTINCT User FROM mysql.user;`
 
   Start
   Kör
`mysql -u username -p`
