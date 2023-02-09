# DATABASE

・CREATE DATABASE fashionEC_db;

# Admins

・CREATE TABLE Admins (admin_id integer NOT NULL AUTO_INCREMENT, admin_name varchar(32), admin_email varchar(60), admin_password varchar(32), admin_delete_flag boolean DEFAULT 0, PRIMARY KEY (admin_id));

・INSERT INTO Admins (admin_name, admin_email, admin_password) VALUES ('テスト', 'aaa@groove-gear.co.jp', 'aaaa1234');

# ProductMasters


# Products