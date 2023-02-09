# DATABASE

・CREATE DATABASE fashionEC_db;

# Admins

・CREATE TABLE Admins (admin_id integer NOT NULL AUTO_INCREMENT, admin_name varchar(32), admin_email varchar(60), admin_password varchar(32), admin_delete_flag boolean DEFAULT 0, PRIMARY KEY (admin_id));

・INSERT INTO Admins (admin_name, admin_email, admin_password) VALUES ('テスト', 'aaa@groove-gear.co.jp', 'aaaa1234');

# ProductMasters
・CREATE TABLE ProductMasters (product_master_id integer NOT NULL AUTO_INCREMENT, product_master_name varchar(32), master_delete_flag boolean, product_price integer, product cost integer, product_description varchar(255), product_image1 varchar(255), product_image2 varchar(255), product_image3 varchar(255), product_image4 varchar(255), product_image5 varchar(255), admin_id integer, product_exibition_status boolean DEFAULT 0, product_master_created_at datetime DEFAULT CURRENT_TIMESTAMP, PRIMARY KEY (product_master_id), FOREIGN KEY (admin_id) REFERENCES Admins (admin_id));

# Products