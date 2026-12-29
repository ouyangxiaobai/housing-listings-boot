# 房地产信息发布平台

[99源码网 · 项目介绍与原系统资料](https://ym.maptoface.com/archives/56370)

平台围绕房源发布和查询组织业务，用户可查看房源与经纪机构信息，管理人员维护房源、经纪人和文章。

## 原系统运行截图

图片来自原项目的运行记录。公开仓库只提供空表结构，初始化后不会自动出现图中的业务数据。

**图 1　房源推荐与房屋卡片**

![房源推荐与房屋卡片](docs/1.jpg)

**图 2　房源详情**

![房源详情](docs/2.jpg)

**图 3　管理端统计面板**

![管理端统计面板](docs/3.jpg)

**图 4　地图分布视图**

![地图分布视图](docs/4.jpg)

## 架构与源码导航

[父工程](pom.xml) 组织 Maven 模块。[house-common](house-common/pom.xml) 为公共层，[house-biz](house-biz/pom.xml) 负责业务处理，[house-web](house-web/src/main/java/com/ljq/house/HouseApplication.java) 是服务入口。

### 关键数据关系

`city`、`community` 与 `house` 描述房源位置。用户和房源关系见 `house_user`，留言见 `house_msg`，经纪机构见 `agency`。

## 在本地运行

建议使用 JDK 8、Maven 3 和 MySQL 5.7。

### 1. 准备数据库

在 MySQL 客户端中使用独立的测试库，先将 SOURCE 后的路径替换为 [schema.sql](schema.sql) 的绝对路径。脚本共定义 11 张表。

~~~sql
CREATE DATABASE houses CHARACTER SET utf8mb4;
USE houses;
SOURCE D:/demo/housing-listings-boot/schema.sql;
SHOW TABLES;
~~~

### 2. 配置与启动

设置 DB_USERNAME 和 DB_PASSWORD，在 [应用配置](house-web/src/main/resources/application.properties) 中核对端口、文件目录和数据源。

~~~sh
mvn clean install -DskipTests
~~~

在 IDE 中启动 house-web 模块的 com.ljq.house.HouseApplication。邮件、地图和监控相关服务未提供原始凭据。

### 3. 验证入口与排错

浏览器访问 `http://localhost:8083/`。如果房源为空，确认数据库已选择 houses 并补充本地测试记录。后台账号需按 admin 表和登录逻辑初始化。

### 4. 业务验证建议

用虚构城市、小区和房源检查列表、筛选与详情页。若地图未加载，先确认地图服务配置，不影响单独核对房源记录。

## 适用范围

已核对源码入口、数据库表名和配图路径。以上为本地复现步骤，未完成整套系统的编译、数据库导入与联机测试。旧依赖及原有权限逻辑需要进一步审查，仅建议在隔离环境学习。请使用虚构数据，不要开放公网访问。

## 许可

自有代码使用 [MIT](LICENSE)。保留原作者注释，第三方库、界面组件与素材按各自许可使用。

## 本地配置补充

将 `LOCAL_ADMIN_EMAIL` 设置为本地管理员账号的邮箱，未设置时禁止通过该入口新增机构。默认不注册 Druid 监控页面。
