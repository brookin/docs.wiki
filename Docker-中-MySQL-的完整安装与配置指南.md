# Docker 中 MySQL 的完整安装与配置指南

我会为你提供一个完整、可操作的 Docker 安装 MySQL 的示例，并详细解释每一步的含义和作用，即使你是 Docker 新手也能轻松理解。

### 前提条件

确保你的机器已经安装了 Docker 环境。可以通过以下命令验证：

```Bash

docker --version
```

如果显示版本信息，说明 Docker 已安装；如果提示命令不存在，请先安装 Docker。

---

## 一、完整安装步骤（以 MySQL 8.0 为例）

### 步骤 1：拉取 MySQL 镜像

首先从 Docker Hub 拉取官方的 MySQL 镜像（推荐指定具体版本，避免使用 latest 带来的版本不确定性）：

```Bash

# 拉取 MySQL 8.0 镜像（也可替换为 5.7 等版本）
docker pull mysql:8.0
```

**解释**：

- `docker pull`：Docker 拉取镜像的核心命令，作用是从远程镜像仓库（默认 Docker Hub）下载镜像到本地。

- `mysql:8.0`：指定要拉取的镜像名称和版本，`mysql` 是镜像名，`8.0` 是版本标签。

- 拉取完成后，可通过 `docker images` 命令查看本地已有的镜像，确认 mysql:8.0 存在。

### 步骤 2：创建数据卷（可选但强烈推荐）

Docker 容器默认是临时的，容器删除后数据会丢失。创建 Docker 数据卷可以持久化 MySQL 数据：

```Bash

# 创建名为 mysql-data 的数据卷
docker volume create mysql-data
```

**解释**：

- `docker volume create`：创建 Docker 数据卷的命令。

- `mysql-data`：自定义的卷名称，用于映射 MySQL 的数据目录，确保容器删除后数据仍保留在宿主机。

- 可通过 `docker volume inspect mysql-data` 查看数据卷的实际存储路径（宿主机上的目录）。

### 步骤 3：启动 MySQL 容器

这是核心步骤，通过命令创建并启动 MySQL 容器，同时配置关键参数：

```Bash

docker run -d \
  --name mysql8.0 \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=123456 \
  -e MYSQL_CHARACTER_SET_SERVER=utf8mb4 \
  -e MYSQL_COLLATION_SERVER=utf8mb4_unicode_ci \
  mysql:8.0
```

**逐行解释**：

|参数|含义|
|---|---|
|`-d`|后台运行容器（守护进程模式），不占用当前终端。|
|`--name mysql8.0`|给容器命名为 mysql8.0，方便后续管理（如启动/停止容器）。|
|`-p 3306:3306`|端口映射：宿主机的 3306 端口映射到容器内的 3306 端口（宿主机:容器）。|
|`-v mysql-data:/var/lib/mysql`|数据卷映射：将宿主机的 mysql-data 卷挂载到容器的 /var/lib/mysql（MySQL 数据存储目录）。|
|`-e MYSQL_ROOT_PASSWORD=123456`|设置环境变量：指定 MySQL root 用户的密码为 123456（必须设置）。|
|`-e MYSQL_CHARACTER_SET_SERVER=utf8mb4`|设置 MySQL 服务器默认字符集为 utf8mb4（支持emoji等特殊字符）。|
|`-e MYSQL_COLLATION_SERVER=utf8mb4_unicode_ci`|设置默认排序规则为 utf8mb4_unicode_ci。|
|`mysql:8.0`|指定使用的镜像名称和版本。|
### 步骤 4：验证容器是否启动成功

```Bash

# 查看正在运行的容器
docker ps

# 或查看容器日志（确认 MySQL 启动状态）
docker logs mysql8.0
```

**预期结果**：

- `docker ps` 能看到名称为 `mysql8.0`、状态为 `Up` 的容器；

- `docker logs mysql8.0` 日志中能看到 `ready for connections` 字样，说明 MySQL 启动完成。

### 步骤 5：连接容器内的 MySQL

#### 方式 1：进入容器内部连接

```Bash

# 进入 mysql8.0 容器，执行 mysql 命令
docker exec -it mysql8.0 mysql -uroot -p
```

输入步骤 3 中设置的密码（123456），即可进入 MySQL 命令行界面。

#### 方式 2：宿主机直接连接（需安装 MySQL 客户端）

```Bash

# 宿主机通过 3306 端口连接
mysql -h 127.0.0.1 -P 3306 -uroot -p
```

输入密码后即可连接。

---

## 二、常用容器管理命令

```Bash

# 停止 MySQL 容器
docker stop mysql8.0

# 启动已停止的 MySQL 容器
docker start mysql8.0

# 重启 MySQL 容器
docker restart mysql8.0

# 删除 MySQL 容器（需先停止）
docker rm mysql8.0

# 查看 MySQL 容器详细信息
docker inspect mysql8.0
```

---

## 三、注意事项

1. **密码安全**：示例中使用 `123456` 作为密码，生产环境务必设置复杂密码；

2. **端口冲突**：如果宿主机 3306 端口已被占用，可将 `-p 3306:3306` 改为 `-p 3307:3306`（宿主机 3307 端口映射到容器 3306）；

3. **MySQL 5.7 适配**：如果安装 5.7 版本，仅需将镜像标签改为 `mysql:5.7`，其他命令基本一致；

4. **权限问题**：如果宿主机直接挂载目录（而非数据卷），需确保目录权限为 `777` 或匹配 MySQL 容器内的用户权限。

---

### 总结

1. Docker 安装 MySQL 的核心步骤：拉取镜像 → （可选）创建数据卷 → 启动容器（配置端口、数据卷、密码等关键参数）→ 验证并连接；

2. 数据卷 `-v` 是实现 MySQL 数据持久化的关键，避免容器删除后数据丢失；

3. 启动容器时通过 `-e` 设置环境变量，可自定义 MySQL 核心配置（密码、字符集等），无需手动修改配置文件。
