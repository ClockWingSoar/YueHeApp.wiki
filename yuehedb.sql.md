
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
drop table if exists client;

CREATE TABLE `yuehedb`.`client` (
  `id` VARCHAR(7) NOT NULL,
  `shop_id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NOT NULL,
  `age` INT NULL,
  `gender` VARCHAR(10) NULL,
  `symptom` VARCHAR(100) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `id_UNIQUE` (`id` ASC) VISIBLE,
  INDEX `client-shop_idx` (`shop_id` ASC) VISIBLE,
  CONSTRAINT `client-shop`
    FOREIGN KEY (`shop_id`)
    REFERENCES `yuehedb`.`cosmeticshop` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = '客户表';

  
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
   `resigned` VARCHAR(1) NOT NULL,
  PRIMARY KEY (`id`))
COMMENT = '员工表';

drop table if exists role;
CREATE TABLE `yuehedb`.`role` (
  `id` VARCHAR(5) NOT NULL,
  `name` VARCHAR(20) NULL,
  `responsibility` VARCHAR(50) NULL,
  `description` VARCHAR(100) NULL,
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
  `id` VARCHAR(7) NOT NULL,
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
  `id` VARCHAR(8) NOT NULL,
  `sale_id` VARCHAR(7) NOT NULL,
  `operator_id` VARCHAR(5) NOT NULL,
  `tool_id` VARCHAR(5) NOT NULL,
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
  `sale_id` VARCHAR(7) NOT NULL,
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
INSERT INTO `yuehedb`.`beautifyskinitem` (`id`, `name`, `price`, `description`) VALUES ('xm004', '混合斑', '4967', '一般是29800 6次，单价算下来为4967，混合斑即为表皮斑+真皮斑');
INSERT INTO `yuehedb`.`beautifyskinitem` (`id`, `name`, `price`, `description`) VALUES ('xm005', '花青素', '1000', '花青素属于产品，也可算作美肤项目的一种');


INSERT INTO `yuehedb`.`cosmeticshop` (`id`, `name`, `owner`, `contact_method`, `location`, `size`, `discount`, `description`) VALUES ('mr001', '熙泉', 'A女士', '11323423333', '江苏南京', '500', '0.4', '累积总额达50万需要返点5万给店家');
INSERT INTO `yuehedb`.`cosmeticshop` (`id`, `name`, `owner`, `contact_method`, `location`, `size`, `discount`) VALUES ('mr002', '肤语港', 'B女士', '13232232332', '江苏南京', '400', '0.4');
INSERT INTO `yuehedb`.`cosmeticshop` (`id`, `name`, `owner`, `contact_method`, `location`, `size`, `discount`) VALUES ('mr003', '舒心厅', '华星', '13234232214', '江苏无锡', '600', '0.4');

INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg001', '钟悦旻', '10000', '1983-11-14', '悦和创始人', 'n');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg002', '陈康健', '10000', '1981-01-01', '悦和合伙人', 'n');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg003', '石小兰', '10000', '1987-01-01', '悦和合伙人', 'n');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg004', '李明亚', '10000', '1990-01-01', '悦和合伙人', 'n');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg005', '钟翼翔', '3500', '1986-06-18', '悦和打工仔', 'n');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg006', '钟鑫', '4000', '1990-01-01', '悦和之前的操作人，医生', 'y');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg007', '曾文', '4000', '1986-04-01', '悦和之前的操作人，医生', 'y');
INSERT INTO `yuehedb`.`employee` (`id`, `name`, `salary`, `birthday`, `description`, `resigned`) VALUES ('yg008', '杨波', '3500', '1990-01-01', '悦和之前的销售', 'y');



INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js001', '创始人', '管理公司', '创业老板');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js002', '合伙人', '运营管理日常事务', '合伙人');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js003', '专家', '销售美肤项目', '做业绩，美肤方面的专家，制定销售策略，指导美容店员工专业知识');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js004', '操作人', '操作各种美肤仪器', '皮肤领域专家，培训店内员工，操作客人');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js005', '财务', '管理公司财务支出', '各项财务相关数据汇总管理');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js006', '技术', '公司网站，文案，广告', '办公室杂项，技术相关');
INSERT INTO `yuehedb`.`role` (`id`, `name`, `responsibility`, `description`) VALUES ('js007', '司机', '驾驶公司车辆，运送仪器，公司员工，维护车辆', '维护车辆各项事宜');


INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg001', 'js001', '悦总为公司创始人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg001', 'js003', '悦总同时也是公司销售专家');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg002', 'js002', '陈康健为公司合伙人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg002', 'js007', '陈康健为公司司机');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg002', 'js003', '陈康健为公司销售专家');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg003', 'js002', '石小兰为公司合伙人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg003', 'js004', '石小兰为公司医生，操作人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg004', 'js002', '李明亚为公司合伙人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg004', 'js004', '李明亚为公司医生，操作人');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg005', 'js005', '钟翼翔为公司财务');
INSERT INTO `yuehedb`.`organization` (`employee_id`, `role_id`, `description`) VALUES ('yg005', 'js006', '钟翼翔为公司技术');


INSERT INTO `yuehedb`.`tool` (`id`, `name`, `major`, `price`, `buy_date`, `buy_from`, `operate_expense`, `description`) VALUES ('gj001', 'c6', '表皮斑，真皮斑', '300000', '2017-01-01', '广州某厂家', '0', '操作费现在不计算，但以后有可能会，之前操作一次30');
INSERT INTO `yuehedb`.`tool` (`id`, `name`, `major`, `price`, `buy_date`, `buy_from`, `operate_expense`, `description`) VALUES ('gj002', '皮秒', '各种皮肤斑', '200000', '2016-12-01', '广州某厂家', '0', '操作费现在不计算，但以后有可能会，之前操作一次30');
INSERT INTO `yuehedb`.`tool` (`id`, `name`, `major`, `price`, `buy_date`, `buy_from`, `operate_expense`, `description`) VALUES ('gj003', '超声刀', '紧凑皮肤', '50000', '2016-12-01', '广州某厂家', '0', '操作费现在不计算，但以后有可能会，之前操作一次50');
INSERT INTO `yuehedb`.`tool` (`id`, `name`, `major`, `price`, `buy_date`, `buy_from`, `operate_expense`, `description`) VALUES ('gj004', '水光针', '皮肤补水', '20000', '2016-12-01', '广州某厂家', '0', '操作费现在不计算，但以后有可能会，之前操作一次30');
INSERT INTO `yuehedb`.`tool` (`id`, `name`, `major`, `price`, `buy_date`, `buy_from`, `operate_expense`, `description`) VALUES ('gj005', '二氧化碳仪', '疣，痣', '10000', '2016-12-01', '广州某厂家', '0', '操作费现在不计算，但以后有可能会，之前操作一次30');


INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00001', 'mr001', '戴棠', '50', '女性', '表皮斑');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00002', 'mr001', '邱希玟', '50', '女性', '混合斑');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00003', 'mr001', '于京京', '52', '女性', '黑眼圈（表皮斑）黄气 ');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00004', 'mr001', '陆妍洁', '54', '女性', '表皮斑 黄气 黑眼圈');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00005', 'mr001', '王建霞', '55', '女性', '真皮斑+黑眼圈,汗管瘤');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00006', 'mr001', '施静', '57', '女性', '真皮斑+黑眼圈+黄气+循环代谢');
INSERT INTO `yuehedb`.`client` (`id`, `shop_id`, `name`, `age`, `gender`, `symptom`) VALUES ('kh00007', 'mr001', '官媛媛', '43', '女性', '黄气');


INSERT INTO `yuehedb`.`sale` (`id`, `client_id`, `item_id`, `seller_id`, `item_number`, `discount`, `employee_premium`, `shop_premium`, `received_amount`, `create_card_date`, `description`) VALUES ('xs00001', 'kh00001', 'xm001', 'yg001', '5', '0.81', '0', '0', '16800', '2016-10-25', '这里的折扣为计算来的，开卡5次16800，而表皮斑的单次价格为4150，折扣=16800/4150*5');
INSERT INTO `yuehedb`.`sale` (`id`, `client_id`, `item_id`, `seller_id`, `item_number`, `discount`, `employee_premium`, `shop_premium`, `received_amount`, `create_card_date`, `description`) VALUES ('xs00002', 'kh00002', 'xm004', 'yg001', '6', '0.66', '0', '0', '19800', '2016-10-25', '开卡4次，赠送2次，之前的开卡次数耗完了，效果不好，然后免费再给她做的售后');
INSERT INTO `yuehedb`.`sale` (`id`, `client_id`, `item_id`, `seller_id`, `item_number`, `discount`, `employee_premium`, `shop_premium`, `received_amount`, `create_card_date`, `description`) VALUES ('xs00003', 'kh00002', 'xm005', 'yg001', '1', '1', '0', '0', '1000', '2016-10-25', '销售的为产品花青素，同样需要与店家分成，按折扣计算后返回400');


INSERT INTO `yuehedb`.`profile` (`sale_id`, `rest_suite_number`, `create_profile_date`, `description`) VALUES ('xs00001', '0', '2016-10-25', '这里作为档案表的一部分，完整部分可在前台构建');
INSERT INTO `yuehedb`.`profile` (`sale_id`, `rest_suite_number`, `create_profile_date`) VALUES ('xs00002', '0', '2016-10-25');
INSERT INTO `yuehedb`.`profile` (`sale_id`, `rest_suite_number`, `create_profile_date`) VALUES ('xs00003', '0', '2016-10-25');

INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000001', 'xs00001', 'yg006', 'gj002', '2016-10-25', '钟鑫操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000002', 'xs00001', 'yg006', 'gj002', '2016-11-22', '钟鑫操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000003', 'xs00001', 'yg006', 'gj002', '2017-03-05', '钟鑫操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000004', 'xs00001', 'yg006', 'gj002', '2017-04-10', '钟鑫操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000005', 'xs00001', 'yg006', 'gj002', '2017-05-05', '钟鑫操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000006', 'xs00002', 'yg001', 'gj002', '2016-10-25', '钟悦旻操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000007', 'xs00002', 'yg001', 'gj002', '2016-11-23', '钟悦旻操作');
INSERT INTO `yuehedb`.`operation` (`id`, `sale_id`, `operator_id`, `tool_id`, `operation_date`, `description`) VALUES ('cz000008', 'xs00002', 'yg006', 'gj002', '2016-12-30', '钟鑫操作');


```
