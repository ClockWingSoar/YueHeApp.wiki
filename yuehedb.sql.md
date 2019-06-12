
```
use yuehedb; 
drop table if exists cosmeticshop;
CREATE TABLE `yuehedb`.`cosmeticshop` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NOT NULL,
  `owner` VARCHAR(45) NOT NULL,
  `contact_method` VARCHAR(11) NULL,
  `location` VARCHAR(10) NULL,
  `size` INT NULL,
  `discount` FLOAT NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE)
COMMENT = '美容院表';


DROP FOREIGN KEY `client-shop`;
drop table if exists employee;

create table client (id varchar(5), shop_id varchar(5), name varchar(20), age int, gender varchar(10), symptom varchar(100));
ALTER TABLE `yuehedb`.`client` 
CHANGE COLUMN `id` `id` VARCHAR(5) NOT NULL ,
ADD PRIMARY KEY (`id`),
ADD UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE,
ADD UNIQUE INDEX `shop_id_UNIQUE` (`shop_id` ASC) VISIBLE;
, COMMENT = '客户表' ;
ALTER TABLE `yuehedb`.`client` 
ADD CONSTRAINT `client-shop`
  FOREIGN KEY (`shop_id`)
  REFERENCES `yuehedb`.`cosmeticshop` (`id`)
  ON DELETE NO ACTION
  ON UPDATE NO ACTION;
  
drop table if exists beautifySkinItem;
CREATE TABLE `yuehedb`.`beautifySkinItem` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NULL,
  `price` INT NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE)
COMMENT = '美肤项目表';

drop table if exists employee;
CREATE TABLE `yuehedb`.`employee` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NULL,
  `salary` INT NULL,
  `birthday` DATE NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`))
COMMENT = '员工表';

drop table if exists role;
CREATE TABLE `yuehedb`.`role` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NULL,
  `responsibility` VARCHAR(50) NULL,
  `descriptionrolecol` VARCHAR(100) NULL,
  PRIMARY KEY (`id`))
COMMENT = '角色表';



DROP FOREIGN KEY `employee-role`;
DROP FOREIGN KEY `role-employee`;
drop table if exists organization;
CREATE TABLE `yuehedb`.`organization` (
  `employee_id` VARCHAR(5) NOT NULL,
  `role_id` VARCHAR(5) NOT NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`employee_id`, `role_id`),
  INDEX `employee-role_idx` (`role_id` ASC) VISIBLE,
  CONSTRAINT `employee-role`
    FOREIGN KEY (`role_id`)
    REFERENCES `yuehedb`.`role` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `role-employee`
    FOREIGN KEY (`employee_id`)
    REFERENCES `yuehedb`.`employee` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = '组织表';

drop table if exists tool;
CREATE TABLE `yuehedb`.`tool` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NULL,
  `major` VARCHAR(50) NULL,
  `price` INT NULL,
  `buy_date` DATE NULL,
  `buy_from` VARCHAR(20) NULL,
  `operate_expense` INT NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE)
COMMENT = '仪器表';


DROP FOREIGN KEY `sale-client`;
DROP FOREIGN KEY `sale-item`;
DROP FOREIGN KEY `sale-seller`;
drop table if exists sale;
CREATE TABLE `yuehedb`.`sale` (
  `id` VARCHAR(5) NOT NULL,
  `client_id` VARCHAR(5) NOT NULL,
  `item_id` VARCHAR(5) NOT NULL,
  `seller_id` VARCHAR(5) NOT NULL,
  `item_number` INT NOT NULL,
  `discount` FLOAT NULL DEFAULT 1,
  `employee_premium` FLOAT NULL,
  `shop_premium` FLOAT NULL,
  `received_amount` INT NOT NULL,
  `create_card_date` DATE NOT NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE,
  INDEX `sale-client_idx` (`client_id` ASC) VISIBLE,
  INDEX `sale-suite_idx` (`suite_id` ASC) VISIBLE,
  INDEX `sale-seller_idx` (`seller_id` ASC) VISIBLE,
  CONSTRAINT `sale-client`
    FOREIGN KEY (`client_id`)
    REFERENCES `yuehedb`.`client` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `sale-item`
    FOREIGN KEY (`suite_id`)
    REFERENCES `yuehedb`.`beautifyskinitem` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `sale-seller`
    FOREIGN KEY (`seller_id`)
    REFERENCES `yuehedb`.`employee` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = '销售表';


DROP FOREIGN KEY `operation-sale`;
DROP FOREIGN KEY `operation-operator`;
DROP FOREIGN KEY `operation-tool`;
drop table if exists operation;
CREATE TABLE `yuehedb`.`operation` (
  `id` VARCHAR(5) NOT NULL,
  `sale_id` VARCHAR(5) NOT NULL,
  `operator_id` VARCHAR(5) NOT NULL,
  `tool_id` VARCHAR(30) NOT NULL,
  `operation_date` DATE NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE,
  INDEX `operation-sale_idx` (`sale_id` ASC) VISIBLE,
  INDEX `operation-operator_idx` (`operator_id` ASC) VISIBLE,
  INDEX `operation-tool_idx` (`tool_id` ASC) VISIBLE,
  CONSTRAINT `operation-sale`
    FOREIGN KEY (`sale_id`)
    REFERENCES `yuehedb`.`sale` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `operation-operator`
    FOREIGN KEY (`operator_id`)
    REFERENCES `yuehedb`.`employee` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `operation-tool`
    FOREIGN KEY (`tool_id`)
    REFERENCES `yuehedb`.`tool` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = '操作表';

DROP FOREIGN KEY `profile-sale`;
drop table if exists profile;
CREATE TABLE `yuehedb`.`profile` (
  `sale_id` VARCHAR(5) NOT NULL,
  `rest_suite_number` INT NOT NULL,
  `create_profile_date` DATE NULL,
  `description` VARCHAR(100) NULL,
  PRIMARY KEY (`sale_id`),
  CONSTRAINT `profile-sale`
    FOREIGN KEY (`sale_id`)
    REFERENCES `yuehedb`.`sale` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = '档案表';


INSERT INTO `yuehedb`.`beautifyskinitem`
(`id`,
`name`,
`price`,
`description`)
VALUES
('xm001',
'表皮斑',
4150,
'一般是24900 6次，单价算下来为4150');
INSERT INTO `yuehedb`.`beautifyskinitem`
(`id`,
`name`,
`price`,
`description`)
VALUES
('xm002',
'真皮斑',
4967,
'一般是29800 6次，单价算下来为4967');
INSERT INTO `yuehedb`.`beautifyskinitem`
(`id`,
`name`,
`price`,
`description`)
VALUES
('xm003',
'代谢',
4150,
'一般是24900 6次，单价算下来为4150');



```
