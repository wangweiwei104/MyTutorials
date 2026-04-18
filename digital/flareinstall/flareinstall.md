<div align="center">

# flare 安装命令

</div>


**安装命令为：**
```bash
docker run -d --name flare --restart unless-stopped -p 1111:5005 -v /data/Configs/docker/flare/app:/app soulteary/flare
```

**命令已包含您所有自定义项：**
*   **容器名**：`flare`
*   **重启策略**：`unless-stopped`
*   **端口映射**：主机 `1111` → 容器 `5005`
*   **数据卷**：主机目录 `/data/Configs/docker/flare/app` → 容器目录 `/app`

**后续可直接使用的操作提示：**

1.  **首次运行**：直接执行上方命令即可。请确保主机目录 `/data/Configs/docker/flare/app` 已存在。
2.  **管理命令**（基于此固定配置）：
    *   `docker logs flare` （查看日志）
    *   `docker stop flare` （停止容器，因策略为`unless-stopped`，停止后不会自动重启）
    *   `docker start flare` （启动已停止的容器）
    *   `docker restart flare` （重启容器）
3.  **实现开机自启**：如需系统级保障，可依此前建议，将上方完整命令写入 **Systemd 服务文件** 的 `ExecStart=` 行并启用服务。

>[!TIP]
>**配置文件在`flare/app`文件夹下,提前放置在`/data/Configs/docker/flare/app`或者替换均可,三个文件的权限均为`755`**