---
outline: deep
---

# AWS批量下载S3资源

AWS S3中的资源本身没有批量下载的选项，如果有大量的文件需要下载，会比较麻烦。


## AWS CLI

### 1.下载安装

下载地址：`https://awscli.amazonaws.com/AWSCLIV2.msi`

下载后一直下一步就好，C盘空间不够大也可以选择其他盘符。

### 2.验证安装

安装好后桌面不会出现什么图标，要验证可以打开 `cmd` 或 `PowerShell` 输入： 

```bash
aws --version
```

如果可以显示版本号（如 `aws-cli/2.xx.xx`），说明安装成功，可以正常调用。

### 3.连接aws

有两种方式一种是访问密钥配置 `aws configure`，另一种是使用浏览器登录 `aws login`，这里介绍第二种。

**运行登录命令**

在终端输入:

```bash
aws login
```

**浏览器认证**

浏览器会自动打开AWS，用登录信息登录，会让你用现有 AWS 管理控制台凭证。

**自动获取临时凭证**

成功后，CLI会自动获取凭证并保存，有效期最长12小时。

**验证**

终端输入：

```bash
aws sts get-caller-identity
```

会返回账户信息。

**查看资源**

这时就可以在 cli 中使用 `aws s3 ls` 命令可以查看 S3 资源了。

### 4.下载文件

例子：

```bash
aws s3 cp s3://aaron/test/images/ ./images --recursive
```

命令拆解：

|  部分  |  含义  |
| ---- | ---- |
|  aws  |  调用 AWS CLI 命令行工具  |
|  s3  |  指定操作的服务是 Amazon S3（对象存储）  |
|  cp  |  copy 的缩写，表示复制/下载文件  |
|  s3://aaron/test/images/  |  源路径：S3 存储桶 aaron 下的 test/images/ 目录。注意末尾的 / 表示这是一个目录，不是单个文件  |
|  ./images  |  目标路径：你本地当前目录下的 images 文件夹。如果不存在，CLI 会自动创建  |
|  --recursive  |  递归参数：表示把源目录下的所有文件、子目录全部包含进来，而不是只处理单个对象。少了这个参数，cp 无法复制整个目录  |

大概意思就是将 aws 上 `s3://aaron/test/images/` 位置尚的文件放到终端当前位置的 `./images` 文件夹下。