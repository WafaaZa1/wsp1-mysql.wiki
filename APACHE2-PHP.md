##PHP, behöver för att köra:##
- Server, Apache
- LAMP

Apache2
Hitta appache2 mappen
 `* cd /etc/apache2/`
 `* sudo a2enmod userdir`

Ändra i mods-avaiable
 `* cd /etc/apache2/mods-avaiable`

När i den mappen skriv
` * sudo nano php7.2.conf`

Kommentera med # från tills slutet a filen

PHP
Gå till public_html
` * nano info.php`

I den ska det skrivas
` * <?php info(); ?>`