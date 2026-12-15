# 基于SpringBoot+Vue的校园微课资源管理与在线学习系统的设计与实现

**项目编号** `A-155`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-155，基于SpringBoot+Vue的校园微课资源管理与在线学习系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于 Spring Boot + Vue3 的校园微课资源管理与在线学习平台，旨在将校园微课资源的管理与在线学习涉及的诸多功能集中整合到一个服务平台上，支持视频上传、分段学习、笔记同步等核心功能，提高教学资源管理的工作效率和透明化程度。

为管理员提供课程、班级、Assignment、记录、角色、用户等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（Admin）**　系统最高权限，管理所有用户、课程、资源、系统配置等。
- **教师（Teacher）**　上传与管理微课资源、查看学习统计数据。
- **学生（Student）**　浏览课程、在线学习、做笔记、参与互动。
- 菜单根据角色权限动态加载（不同角色登录后看到不同菜单）。

#### 核心功能

登录页面样式需精心设计，符合校园微课学习主题，不能有明显AI痕迹。

**注册功能**

支持新用户注册，选择角色（教师/学生）。注册页面与登录页面风格统一。表单验证（用户名唯一性、密码强度等）。

**菜单管理**

- 菜单支持多级层次结构（父菜单/子菜单）。
- **菜单项包含**　菜单名称、路径、图标、排序、状态等。
- 菜单管理入口在菜单管理和分配菜单界面中隐藏，仅管理员可见。

管理员可对所有用户进行增删改查。

**个人信息管理**

用户可查看和修改个人基本信息（昵称、手机号、邮箱等）。支持修改密码（需验证旧密码）。支持上传头像（使用图片上传组件，非URL方式）。头像上传后需同步更新页面右上角头像显示。

**课程管理**

- **课程字段包含**　课程名称、所属分类、封面图片、课程简介、授课教师、课程状态、创建时间等。
- 封面图片使用图片上传组件。
- 支持按课程名称、分类、教师、状态等条件搜索。
- 教师只能管理自己创建的课程。

**视频资源管理（微课视频）**

- 支持视频文件上传（文件保存至 D 盘项目同名目录下）。
- **视频信息包含**　视频标题、所属课程、视频文件、视频时长、排序号、上传时间等。
- 支持分段设置（将一个长视频划分为多个学习段落）。

**课程浏览**

学生可浏览所有已发布课程。支持按分类、关键词筛选课程。课程展示包含封面、名称、教师、简介等。

**视频在线播放**

支持分段学习（按章节/段落切换）。播放器支持暂停、快进、音量控制等基本操作。

**学习笔记功能**

学生在观看视频时可以添加笔记。笔记与视频时间点关联（笔记同步）。可按课程查看自己的所有笔记。

**学习进度记录**

系统自动记录学生每门课程的学习进度。记录已学习的视频章节及进度百分比。学生可在个人中心查看学习进度总览。

**课程评论/讨论**

学生可在课程下发表评论/提问。教师可回复学生的评论/提问。

学生可对已学习的课程进行评分。

**文件上传管理**

所有文件（图片、视频、文档）上传保存位置统一为 D 盘项目同名目录。图片上传统一使用上传组件，不使用URL方式。

学生和教师可查看公告列表。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/02.jpg)

[![演示视频 01:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-155/09.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-155」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
