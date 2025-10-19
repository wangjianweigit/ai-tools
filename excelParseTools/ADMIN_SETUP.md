# 管理员权限配置说明

## 📋 功能概述

Excel解析工具集成了简易的管理员权限控制功能，通过URL参数来控制删除任务等敏感操作的访问权限。

## 🔑 权限控制方式

本工具采用**URL参数控制**的简易方式，无需密码登录：

- **普通模式**: `http://localhost:5001/excel-tools/tasks`
- **管理员模式**: `http://localhost:5001/excel-tools/tasks?manager=true`

⚠️ **安全提示**: 
- 这是一种轻量级的权限控制方案
- 适用于内网环境或可信用户场景
- 如需更严格的安全控制，请配合网络防火墙、VPN等措施

## 🎯 使用指南

### 1. 普通用户模式（默认）

访问地址：`http://localhost:5001/excel-tools/tasks`

**可用功能**：
- ✅ 查看所有任务
- ✅ 查看任务详情
- ✅ 查看规则配置
- ✅ 下载源文件和结果文件
- ✅ 重启任务
- ❌ **删除任务**（点击会提示需要管理员权限）

**删除操作**：
- 点击删除按钮时，会弹出提示：
  ```
  ❌ 需要管理员权限！
  
  请在URL中添加 ?manager=true 参数访问管理模式。
  例如：http://localhost:5001/excel-tools/tasks?manager=true
  ```

### 2. 管理员模式

访问地址：`http://localhost:5001/excel-tools/tasks?manager=true`

**额外功能**：
- ✅ 删除单个任务
- ✅ 批量删除已完成任务
- ✅ 批量删除失败任务

### 3. 快速切换

在任务管理页面，当提示需要管理员权限时：
1. 点击"确定"
2. 在浏览器地址栏的URL末尾添加 `?manager=true`
3. 按回车刷新页面
4. 现在可以执行删除操作

## 🔒 安全特性

1. **前端验证**: JavaScript检查URL参数，控制删除功能的可用性
2. **用户提示**: 明确告知用户需要管理员权限，并提供正确的URL
3. **操作确认**: 所有删除操作都需要二次确认
4. **轻量级设计**: 无需密码管理，降低使用复杂度

## 📝 API接口

### 删除任务
- **DELETE** `/excel-tools/delete_task/<task_id>`
- 无需额外权限验证（由前端控制访问）

## ❓ 常见问题

### Q: 如何启用管理员权限？
A: 在URL中添加 `?manager=true` 参数即可。

### Q: 这种方式安全吗？
A: 
- 适用于内网环境或可信用户场景
- 建议配合以下措施增强安全性：
  - 网络防火墙限制访问IP
  - VPN或内网专线访问
  - Nginx反向代理+基础认证
  - 定期审计操作日志

### Q: 如何禁止删除操作？
A: 不要将带有 `?manager=true` 的URL分享给其他用户。

### Q: 能否添加密码保护？
A: 可以。如需密码保护，建议在Nginx层配置HTTP基础认证：
```nginx
location /excel-tools/tasks {
    auth_basic "管理员区域";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

### Q: 刷新页面后管理员权限会丢失吗？
A: 不会。只要URL中保留 `?manager=true` 参数，权限就会一直有效。

## 🛠️ 进阶配置

### 方法1: Nginx基础认证（推荐生产环境）

```nginx
location ~ ^/excel-tools/tasks.*manager=true {
    auth_basic "管理员验证";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://localhost:5001;
}
```

创建密码文件：
```bash
htpasswd -c /etc/nginx/.htpasswd admin
```

### 方法2: IP白名单

```nginx
location ~ ^/excel-tools/tasks.*manager=true {
    allow 192.168.1.0/24;  # 允许内网
    deny all;               # 拒绝其他
    proxy_pass http://localhost:5001;
}
```

## 🚀 部署建议

1. **内网环境**: 确保服务仅在内网可访问
2. **访问控制**: 使用防火墙或VPN限制访问
3. **URL保护**: 不要在公共场所展示带有 `manager=true` 的URL
4. **日志审计**: 定期检查删除操作日志
5. **备份策略**: 定期备份数据，防止误删除

## 📞 技术支持

如有问题，请联系开发团队：
- 团队：AI基础核心团队
- 联系人：承枫(01099)
- 邮箱：jianwei.w@example.com

