---
outline: deep
---

# Linux 文件权限

Linux 文件权限管理主要包括文件权限设置、用户管理、用户组管理以及用户信息管理。

Linux 通过用户（User）、用户组（Group）和其他用户（Other）来控制文件和目录的访问权限。

## 一、文件权限管理

### 1. chmod（修改文件权限）

**作用：** 修改文件或目录的访问权限。

**基本语法：**

```bash
chmod [选项] 权限 文件名
```

**Linux 三种基本权限：**

| 权限 | 字母 | 数字 | 作用 |
|---|---|---|---|
| 读取 | r | 4 | 读取文件内容 |
| 写入 | w | 2 | 修改文件内容 |
| 执行 | x | 1 | 执行文件 |

**权限对应关系：**

| 权限组合 | 数字 |
|---|---|
| rwx | 7 |
| rw- | 6 |
| r-x | 5 |
| r-- | 4 |
| -wx | 3 |
| -w- | 2 |
| --x | 1 |
| --- | 0 |

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-R` | 递归修改目录及其内部文件权限 |
| `-v` | 显示权限修改过程 |

**常用示例：**

```bash
# 所有者拥有读写执行权限，其他用户拥有读取和执行权限
chmod 755 test.sh

# 所有人拥有读取权限，所有者额外拥有写入权限
chmod 644 test.txt

# 所有人拥有读写执行权限
chmod 777 test.sh

# 给所有者增加执行权限
chmod u+x test.sh

# 给所属组增加写入权限
chmod g+w test.txt

# 给其他用户删除写入权限
chmod o-w test.txt

# 递归修改目录权限
chmod -R 755 /home/project
```

**权限对象说明：**

| 字母 | 含义 |
|---|---|
| u | 文件所有者（User） |
| g | 文件所属组（Group） |
| o | 其他用户（Other） |
| a | 所有用户（All） |

**注意事项：**

- `chmod 777` 会给所有用户开放全部权限，不建议随意使用。
- 修改目录权限时需要注意，目录的 `x` 权限决定用户能否进入目录和访问其中的项目。
- `-R` 会递归修改目录内的所有文件和子目录，使用前需要确认目标路径。

### 2. chown（修改文件所有者）

**作用：** 修改文件或目录的所有者，也可以同时修改所属用户组。

**基本语法：**

```bash
chown [选项] 用户名[:用户组] 文件名
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-R` | 递归修改目录及其内部文件 |
| `-v` | 显示修改过程 |

**常用示例：**

```bash
# 修改文件所有者
chown user1 test.txt

# 修改目录所有者
chown user1 project

# 同时修改所有者和所属组
chown user1:developers test.txt

# 只修改所属组
chown :developers test.txt

# 递归修改目录所有者和所属组
chown -R user1:developers /home/project

# 使用管理员权限修改
sudo chown user1 test.txt
```

**注意事项：**

- 普通用户通常不能随意修改文件所有者，需要管理员权限。
- 修改所有者不会自动修改文件的读写执行权限。

### 3. chgrp（修改文件所属组）

**作用：** 修改文件或目录所属的用户组。

**基本语法：**

```bash
chgrp [选项] 用户组 文件名
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-R` | 递归修改目录及其内部文件 |
| `-v` | 显示修改过程 |

**常用示例：**

```bash
# 修改文件所属组
chgrp developers test.txt

# 修改目录所属组
chgrp developers project

# 递归修改目录所属组
chgrp -R developers /home/project

# 使用管理员权限修改
sudo chgrp developers test.txt
```

**三个命令的区别：**

| 命令 | 作用 |
|---|---|
| chmod | 修改文件访问权限 |
| chown | 修改文件所有者及所属组 |
| chgrp | 修改文件所属组 |

---

## 二、用户管理

### 1. useradd（创建用户）

**作用：** 创建 Linux 用户。

**基本语法：**

```bash
useradd [选项] 用户名
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-m` | 创建用户家目录 |
| `-d` | 指定用户家目录 |
| `-s` | 指定登录 Shell |
| `-g` | 指定主要用户组 |
| `-G` | 指定附加用户组 |
| `-u` | 指定用户 UID |

**常用示例：**

```bash
# 创建用户
sudo useradd user1

# 创建用户并创建家目录
sudo useradd -m user1

# 创建用户并指定家目录
sudo useradd -m -d /home/user1 user1

# 创建用户并指定登录 Shell
sudo useradd -m -s /bin/bash user1

# 创建用户并指定附加用户组
sudo useradd -m -G developers user1
```

**注意：**

创建用户后，可以使用 `passwd` 命令设置密码。

```bash
sudo passwd user1
```

### 2. usermod（修改用户信息）

**作用：** 修改已经存在的用户信息。

**基本语法：**

```bash
usermod [选项] 用户名
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-aG` | 将用户添加到附加用户组 |
| `-g` | 修改主要用户组 |
| `-d` | 修改用户家目录 |
| `-s` | 修改登录 Shell |
| `-l` | 修改用户名 |
| `-L` | 锁定用户 |
| `-U` | 解锁用户 |

**常用示例：**

```bash
# 将 user1 添加到 developers 用户组
sudo usermod -aG developers user1

# 修改用户主要用户组
sudo usermod -g developers user1

# 修改用户家目录（同时移动原家目录内容）
sudo usermod -d /home/newuser -m user1

# 修改登录 Shell
sudo usermod -s /bin/bash user1

# 修改用户名
sudo usermod -l user2 user1

# 锁定用户
sudo usermod -L user1

# 解锁用户
sudo usermod -U user1
```

**重点注意：**

添加附加用户组时，一定要注意 `-aG` 和 `-G` 的区别。

```bash
# 推荐：在原有附加用户组基础上追加
sudo usermod -aG developers user1

# 注意：可能替换原有附加用户组
sudo usermod -G developers user1
```

### 3. userdel（删除用户）

**作用：** 删除 Linux 用户。

**基本语法：**

```bash
userdel [选项] 用户名
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-r` | 同时删除用户家目录及邮件文件 |

**常用示例：**

```bash
# 删除用户
sudo userdel user1

# 删除用户并删除家目录
sudo userdel -r user1
```

**注意事项：**

删除用户前应确认该用户没有正在运行的重要进程，并确认是否需要保留其文件。

### 4. passwd（设置或修改用户密码）

**作用：** 设置或修改 Linux 用户密码。

**基本语法：**

```bash
passwd [用户名]
```

**常用示例：**

```bash
# 修改当前用户密码
passwd

# 修改指定用户密码
sudo passwd user1

# 锁定用户密码
sudo passwd -l user1

# 解锁用户密码
sudo passwd -u user1

# 查看密码状态
sudo passwd -S user1
```

### 5. id（查看用户信息）

**作用：** 查看用户的 UID、GID 和所属用户组。

**基本语法：**

```bash
id [用户名]
```

**常用示例：**

```bash
# 查看当前用户信息
id

# 查看指定用户信息
id user1
```

**示例输出：**

```text
uid=1001(user1) gid=1001(user1) groups=1001(user1),2000(developers)
```

字段说明：

| 字段 | 含义 |
|---|---|
| uid | 用户 ID |
| gid | 主要用户组 ID |
| groups | 用户所属的全部用户组 |

### 6. whoami（查看当前用户）

**作用：** 查看当前登录终端所使用的用户名。

**常用示例：**

```bash
whoami
```

### 7. su（切换用户）

**作用：** 切换到其他 Linux 用户。

**基本语法：**

```bash
su [选项] 用户名
```

**常用示例：**

```bash
# 切换到 user1
su user1

# 切换到 root
su -

# 切换到 user1，并加载其登录环境
su - user1
```

**su 和 su - 的区别：**

| 命令 | 作用 |
|---|---|
| `su user1` | 切换用户，通常保留当前环境变量 |
| `su - user1` | 切换用户，并加载目标用户的登录环境 |

### 8. sudo（以其他用户身份执行命令）

**作用：** 以其他用户身份执行命令，默认通常以 root 管理员身份执行。

**基本语法：**

```bash
sudo 命令
```

**常用示例：**

```bash
# 查看 root 目录
sudo ls /root

# 安装软件
sudo apt install nginx

# 编辑系统配置文件
sudo vim /etc/hosts

# 以 root 身份进入 Shell
sudo -i
```

**注意事项：**

- 当前用户需要具有 sudo 授权。
- sudo 通常验证当前用户的密码，而不是 root 用户的密码。
- 不要随意使用 sudo 执行不熟悉的命令。

---

## 三、用户组管理

### 1. groupadd（创建用户组）

**作用：** 创建新的 Linux 用户组。

**基本语法：**

```bash
groupadd [选项] 用户组名称
```

**常用参数：**

| 参数 | 作用 |
|---|---|
| `-g` | 指定用户组 GID |

**常用示例：**

```bash
# 创建用户组
sudo groupadd developers

# 创建用户组并指定 GID
sudo groupadd -g 2000 developers
```

### 2. groups（查看用户所属组）

**作用：** 查看当前用户或指定用户所属的用户组。

**基本语法：**

```bash
groups [用户名]
```

**常用示例：**

```bash
# 查看当前用户所属组
groups

# 查看指定用户所属组
groups user1
```

---

## 四、用户与权限信息文件

Linux 将用户和用户组的基本信息保存在系统文件中。

### 1. /etc/passwd（用户信息文件）

**作用：** 保存 Linux 用户的基本信息。

**查看命令：**

```bash
cat /etc/passwd
```

**文件格式：**

```text
用户名:密码占位符:UID:GID:用户描述:家目录:登录Shell
```

**示例：**

```text
user1:x:1001:1001:User:/home/user1:/bin/bash
```

| 字段 | 含义 |
|---|---|
| user1 | 用户名 |
| x | 密码占位符 |
| 1001 | UID |
| 1001 | 主要 GID |
| User | 用户描述 |
| /home/user1 | 用户家目录 |
| /bin/bash | 登录 Shell |

### 2. /etc/shadow（用户密码信息文件）

**作用：** 保存用户密码哈希以及密码有效期等安全信息。

**查看命令：**

```bash
sudo cat /etc/shadow
```

**文件格式：**

```text
用户名:密码哈希:最后修改日期:最小间隔:最大间隔:警告时间:失效时间:账户过期时间:保留字段
```

**注意事项：**

- 普通用户通常没有权限读取该文件。
- 密码以哈希形式保存，不是明文密码。
- 该文件属于重要的系统安全文件，不要随意修改。

### 3. /etc/group（用户组信息文件）

**作用：** 保存 Linux 用户组的基本信息。

**查看命令：**

```bash
cat /etc/group
```

**文件格式：**

```text
用户组名称:密码占位符:GID:用户列表
```

**示例：**

```text
developers:x:2000:user1,user2
```

| 字段 | 含义 |
|---|---|
| developers | 用户组名称 |
| x | 密码占位符 |
| 2000 | GID |
| user1,user2 | 附加到该组的用户 |

**注意：**

这里的用户列表主要显示附加用户组成员，用户的主要用户组关系应结合 `/etc/passwd` 和 `id` 一起理解。

---

## 五、本章命令总结

### 文件权限管理

| 命令 | 作用 |
|---|---|
| `chmod` | 修改文件权限 |
| `chown` | 修改文件所有者 |
| `chgrp` | 修改文件所属组 |

### 用户管理

| 命令 | 作用 |
|---|---|
| `useradd` | 创建用户 |
| `usermod` | 修改用户信息 |
| `userdel` | 删除用户 |
| `passwd` | 设置或修改密码 |
| `id` | 查看用户信息 |
| `whoami` | 查看当前用户 |
| `su` | 切换用户 |
| `sudo` | 以其他用户身份执行命令 |

### 用户组管理

| 命令 | 作用 |
|---|---|
| `groupadd` | 创建用户组 |
| `groups` | 查看用户所属组 |

### 用户信息文件

| 文件 | 作用 |
|---|---|
| `/etc/passwd` | 用户基本信息 |
| `/etc/shadow` | 用户密码哈希及有效期信息 |
| `/etc/group` | 用户组基本信息 |

---
