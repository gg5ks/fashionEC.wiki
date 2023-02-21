# DATABASE

データベース作成

・CREATE DATABASE fashionEC_db;

# Admins

テーブル作成

・CREATE TABLE Admins (admin_id integer NOT NULL AUTO_INCREMENT, admin_name varchar(32), admin_email varchar(60), admin_password varchar(32), admin_delete_flag boolean DEFAULT 0, PRIMARY KEY (admin_id));

テストアカウント作成

・INSERT INTO Admins (admin_name, admin_email, admin_password) VALUES ('テスト', 'aaa@groove-gear.co.jp', 'aaaa1234');

# Colors

テーブル作成

・CREATE TABLE Colors (color_id integer NOT NULL AUTO_INCREMENT, color_name varchar(32), color_category integer, color_css_number varchar(32), PRIMARY KEY (color_id));

色レコード挿入

・INSERT INTO Colors (color_name, color_category, color_css_number) VALUES
('white', 00, '#ffffff'),
('gray', 07, '#808080'),
('black', 09, '#000000'),
('red', 10, '#ff0000'),
('orange', 20, '#ffa500'),
('brown', 30, '#a0522d'),
('yellow', 40, '#ffff00'),
('green', 50, '#008000'),
('blue', 60, '#0000ff'),
('purple', 70, '#800080');

# ProductMasters 

テーブル作成

・CREATE TABLE ProductMasters (product_master_id integer NOT NULL AUTO_INCREMENT, product_master_name varchar(32), master_delete_flag boolean DEFAULT 0, product_price integer, product_cost integer, product_description varchar(255), product_image1 varchar(255), product_image2 varchar(255), product_image3 varchar(255), product_image4 varchar(255), product_image5 varchar(255), admin_id integer, product_exibition_status boolean, product_master_created_at datetime DEFAULT CURRENT_TIMESTAMP, PRIMARY KEY (product_master_id), FOREIGN KEY (admin_id) REFERENCES Admins (admin_id));

# Products

テーブル作成

・CREATE TABLE Products (product_id integer NOT NULL AUTO_INCREMENT, product_master_id integer, product_color_id integer, product_size varchar(32), stock_quantity integer, product_delete_flag boolean DEFAULT 0, admin_id integer, PRIMARY KEY (product_id), FOREIGN KEY (admin_id) REFERENCES Admins (admin_id), FOREIGN KEY (product_master_id) REFERENCES ProductMasters (product_master_id), FOREIGN KEY (product_color_id) REFERENCES Colors (color_id));


# Users

テーブル作成

・Create table Users (
   user_id integer NOT NULL AUTO_INCREMENT,
   user_name varchar(32),
   user_delete_flag boolean default 0,
   user_email varchar(32),
   user_password varchar(32),
   user_postid integer,
   user_address varchar(255),
   user_tell varchar(32),
   user_created_at datetime DEFAULT CURRENT_TIMESTAMP,
   PRIMARY KEY (user_id)
 );

ユーザーレコードの挿入
Insert into Users (
   user_name,user_email,user_password,user_postid,user_address,user_tell
)values(
   "user","u","u",1234567,"user and user","1234567890"
);

# Cart_items
テーブル作成

・Create table Cart_items (
cart_item_id integer NOT NULL AUTO_INCREMENT,
user_id integer,
product_id integer,
product_quantity integer,
cart_added_date datetime DEFAULT CURRENT_TIMESTAMP,
cart_delete_flg boolean DEFAULT 0, 
PRIMARY KEY (cart_item_id), 
FOREIGN KEY (product_id) REFERENCES Products (product_id),
FOREIGN KEY (user_id) REFERENCES Users (user_id)
);