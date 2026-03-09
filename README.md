# 简单论坛系统 (Simple Forum)

基于 RuoYi 若依前后端分离框架开发的简易论坛系统

## 项目简介

本项目是一个基于 Spring Boot + Vue 的前后端分离论坛系统，基于知名的 RuoYi 框架开发。系统实现了论坛的核心功能，包括发帖、回复、签到、点赞、金币交易和悬赏等功能。

## 技术栈

### 后端技术
- Spring Boot
- Spring Security
- MyBatis
- Redis
- Druid 数据库连接池
- JWT 令牌认证

### 前端技术
- Vue.js
- Element UI
- Axios
- Vuex
- Vue Router

## 主要功能

### 核心功能
- **帖子管理**: 支持发布帖子、编辑帖子、删除帖子
- **回复评论**: 支持对帖子进行回复和评论
- **签到系统**: 用户每日签到获取金币奖励
- **点赞功能**: 支持对帖子和回复进行点赞
- **金币系统**: 金币交易记录和金币余额管理
- **悬赏功能**: 支持发布悬赏帖子和回答悬赏问题

### 用户功能
- 用户注册与登录
- 个人信息管理
- 我的帖子/回复查看
- 消息通知

### 管理功能
- 帖子审核与管理
- 用户管理
- 标签管理
- 版块管理

## 环境要求

- JDK >= 1.8
- MySQL >= 5.7
- Redis (最新版本)
- Node.js >= 14.x
- Maven >= 3.x
- npm >= 6.x

## 项目部署

### 数据库配置

1. 创建数据库并导入 SQL 脚本
   ```bash
   # 在 MySQL 中执行
   source sql/ry.sql
   ```

2. 修改数据库配置文件
   - 文件位置：`ruoyi-admin/src/resources/application-druid.yml`
   - 修改数据库连接信息（用户名、密码、URL）

3. 修改 Redis配置
   - 文件位置：`ruoyi-admin/src/resources/application.yml`
   - 配置 Redis 连接信息

### 后端启动

#### Windows 环境
```bash
# 方式一：使用批处理文件
bin\package.bat
bin\run.bat

# 方式二：使用 Maven 命令
cd ruoyi-admin
mvn clean install
mvn spring-boot:run
```

#### Linux 环境
```bash
# 方式一：使用 shell 脚本
./ry.sh

# 方式二：使用 Maven 命令
cd ruoyi-admin
mvn clean install
mvn spring-boot:run
```

### 前端启动

#### Windows 环境
```bash
cd ruoyi-ui
npm install
npm run dev
```

#### Linux 环境
```bash
cd ruoyi-ui
npm install
npm run dev
```

### 访问地址

- 前端访问：http://localhost:80
- 后端接口：http://localhost:8080
- Swagger 文档：http://localhost:8080/swagger-ui/index.html

## 默认账号

- 管理员账号：`admin`
- 默认密码：`admin123`

**注意**: 首次使用时请及时修改默认密码，确保系统安全！

## 项目结构

```
simple-forum-RuoYi-master/
├── ruoyi-admin          # 后端启动模块
├── ruoyi-common         # 公共模块
├── ruoyi-framework      # 框架配置模块
├── ruoyi-system         # 系统业务模块
├── ruoyi-forum          # 论坛业务模块
├── ruoyi-quartz         # 定时任务模块
├── ruoyi-generator      # 代码生成模块
├── ruoyi-ui             # 前端 Vue 项目
├── sql                  # 数据库脚本
└── bin                  # 启动脚本
```

## 核心模块说明

### ruoyi-forum 模块
论坛核心业务模块，包含以下功能：
- 帖子管理 (Post)
- 回复管理 (Reply/Answer)
- 版块管理 (Board)
- 标签管理 (Tag)
- 金币系统 (Coins)
- 签到系统 (CheckIn)
- 点赞系统 (Like)
- 悬赏系统 (Bounty)

## 常见问题

### 1. 启动时数据库连接失败
- 检查 MySQL 服务是否启动
- 确认数据库用户名密码配置正确
- 确认数据库已创建并成功导入 SQL 脚本

### 2. Redis 连接失败
- 检查 Redis 服务是否启动
- 确认 Redis配置中的 host 和 port 正确
- 如有密码请配置 password

### 3. 前端页面空白
- 检查 Node.js 版本是否符合要求
- 清除浏览器缓存
- 检查后端接口是否正常启动

## 开发建议

1. 开发前请先熟悉 RuoYi 框架的官方文档
2. 修改代码后请重新启动对应模块
3. 前端修改后可实时预览，后端修改需重启服务
4. 建议使用 IDEA 或 Eclipse 进行后端开发
5. 建议使用 VSCode 或 WebStorm 进行前端开发

## 许可证

本项目基于 RuoYi 框架开发，遵循相应的开源协议。

## 联系方式

如有问题或建议，欢迎提交 Issue。