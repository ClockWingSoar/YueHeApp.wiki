# Welcome to the YueHeApp wiki!

---

## # How to design the database for YueHeWebsite
##  1. initial concept
### 1.1 tables
#### 1.1.1 client 客户表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|shop_id|varchar(5)|fk|所属美容院标识|#外键自美容院表
|name|varchar(20)||姓名|
|age|int||年龄|
|gender|varchar(10)||性别，通常女性|
|symptom|varchar(500)||皮肤问题症状|

#### 1.1.2 cosmeticshop 美容院表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|name|varchar(20)||名称|
|owner|varchar(20)||老板|
|contact_method|varchar(11)||联系方式|
|location|varchar(10)||地点|
|size|int||规模|
|discount|float||折扣点|
|description|varchar(500)||简介|

#### 1.1.3 beautifyskinitem 美肤项目表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|name|varchar(20)||名称|
|price|int||价格-单价|
|description|varchar(100)||简介|

#### 1.1.4 employee 员工表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|name|varchar(20)||姓名|
|salary|int||工资|
|birthday|date||出生年月|
|description|varchar(100)||简介|

#### 1.1.5 role 角色表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|name|varchar(20)||名称|
|responsibility|varchar(100)||职责|
|description|varchar(100)||简介|

#### 1.1.6 organization 组织表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|employee_id|varchar(5)|pk&fk|唯一员工标识|#外键自员工表
|role_id|varchar(5)|pk&fk|唯一角色标识|
|description|varchar(100)||简介|

#### 1.1.7 tool 仪器表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一标识|
|name|varchar(20)||名称|
|major|varchar(100)||主治方向|
|price|int||购买价格|
|buy_date|date||购买日期|
|buy_from|varchar(20)||购买厂家|
|operate_expense|int|||操作费用|
|description|varchar(500)||简介|


#### 1.1.8 sale 销售表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一销售卡标识|
|client_id|varchar(5)|fk|唯一客户标识|
|item_id|varchar(5)|fk|唯一美肤套餐标识|
|seller_id|varchar(5)|fk|唯一销售人员标识| #外键自员工表
|item_number|int||开卡次数|
|discount|decimal||给客户的优惠力度|
|employee_premium|decimal||给美容店员工的奖励|
|shop_premium|float||给美容院的回扣|
|received_amount|int||实际入账金额|
|create_card_date|date||开卡日期|
|description|varchar(500)||简介|

#### 1.1.9 operation 操作表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|id|varchar(5)|pk|唯一操作标识| 
|sale_id|varchar(5)|fk|唯一销售卡标识| #外键自销售表
|operator_id|varchar(5)|fk|唯一操作人标识|#外键自员工表
|tool_id|varchar(30)|fk|操作仪器标识|#外键自仪器表
|operation_date|date||操作日期|#同一张卡一天之内可能操作多次
|description|varchar(500)||简介|

#### 1.1.10 profile 档案表
|column name|column type|pk/fk|column description|
|------------|--------|-----|--------------------|
|sale_id|varchar(5)|pk&fk|唯一销售卡标识| #外键自销售表
|rest_suite_number|int||剩余次数|
|create_profile_date|date||建档日期|
|description|varchar(500)||简介|