
# 一、系统层加固

## 1、系统与软件更新

```bash
# CentOS / Rocky / Alma
yum update -y

# Ubuntu / Debian
apt update && apt upgrade -y
````

## 2、关闭无用服务

```bash
systemctl list-unit-files --type=service | grep enabled
```

停掉不需要的：

```bash
systemctl disable rpcbind --now
systemctl disable avahi-daemon --now
```

## 3、防火墙最小化开放（非常关键）

只允许 Web + SSH

```bash
# firewalld
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
```

**SSH 只允许固定 IP（强烈建议）**

```bash
firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="你的IP" service name="ssh" accept'
firewall-cmd --reload
```

---

# 二、SSH 加固

编辑配置文件：

```bash
vim /etc/ssh/sshd_config
```

推荐配置：

```conf
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers deploy www
MaxAuthTries 3
```

重启 SSH：

```bash
systemctl restart sshd
```

> ⚠️ 注意：**一定要确认你能使用密钥登录后再关闭密码登录**

---

# 三、Web 目录与权限加固（重点）

## 1、所有 PHP 文件权限

```bash
find /www -type f -name "*.php" -exec chmod 644 {} \;
find /www -type d -exec chmod 755 {} \;
```

## 2、禁止 Web 写代码目录

```bash
chattr -R +i /www/*.php
```

## 3、上传目录“只可写不可执行”

```bash
chmod 733 /www/upload
```

---

# 四、Nginx / Apache 加固（极其重要）

## 1、禁止上传目录执行 PHP

```nginx
location ~ ^/(upload|tmp|cache|runtime)/.*\.php$ {
    return 403;
}
```

## 2、隐藏版本信息

```nginx
server_tokens off;
```

## 3、禁止可疑后缀

```nginx
location ~* \.(php5|phtml|phar)$ {
    deny all;
}
```

---

# 五、PHP 核心安全加固（必做）

编辑 `php.ini`：

## 1、禁用高危函数（可使用宝塔默认）

```ini
disable_functions = eval,assert,system,exec,passthru,shell_exec,popen,proc_open,pcntl_exec
```

## 2、关闭远程文件

```ini
allow_url_fopen = Off
allow_url_include = Off
```

## 3、限制文件访问

```ini
open_basedir = /www:/tmp
```

## 4、隐藏 PHP 信息

```ini
expose_php = Off
display_errors = Off
log_errors = On
```

重启 PHP：

```bash
systemctl restart php-fpm
```

---

# 六、WebShell / 恶意行为防护

## 1、WAF 基础规则（最低要求）

```text
eval(
base64_decode
gzinflate
Srv:
clipboardData
MutationObserver
```

## 2、Nginx 限制危险请求头

```nginx
if ($http_srv != "") {
    return 403;
}
```

---

# 七、日志与审计（防复发）

## 1、开启访问日志

```nginx
access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;
```

## 2、实时监控异常请求

```bash
tail -f /var/log/nginx/access.log | grep -Ei "srv|base64|eval"
```

## 3、定期扫描（建议写进 cron）

```bash
grep -R -E "(eval\(|gzinflate|base64_decode|file_put_contents|require\s+\$)" /www
```

---

# 八、系统级防护（加分项）

## 1、Fail2ban（强烈建议）

```bash
yum install fail2ban -y
systemctl enable fail2ban --now
```

## 2、文件完整性监控（AIDE）

```bash
yum install aide -y
aide --init
```

```
```
