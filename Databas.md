Kommandon
Skapa en databas
* create database "name"
Visa databaser eller tables:

* show "name"
Använd databas

`use "database name";`
Skapa ett table med rader och kolumner:

`create table "name" (id int unsigned auto_increment, primary key (id)) engine=innodb;`
Lägg till rad

`alter table "name" add "fält" "typ t.ex. string eller int" "värde (null, not null)";`
Visa vad som finns i valt table:

`describe "table name";`
Lägg till något i ett fält i ett table:

`insert into "table name" (fält t.ex. body) values (värden);`
Visa vad som finns i valt fält:

`select * from "table name";`