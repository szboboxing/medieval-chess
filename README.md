# medieval-chess

King's Gambit —— 3D 国际象棋游戏（heizicao 汉化版）的 **飞牛 NAS（fnOS）Docker Compose 部署配置**。

纯前端 Web 游戏，容器内监听 80 端口，无需挂载数据卷、无需配置环境变量。

## 部署（飞牛 NAS）

1. 飞牛 NAS → **Docker** → **项目** → **新建项目**
2. 粘贴下面的 Compose 代码 → 检查变更 → 应用
3. 浏览器访问 `http://飞牛NAS的IP:8080`

Compose 代码（飞牛部署直接复制）：

```yaml
services:
  medieval-chess:
    container_name: medieval-chess
    image: heizicao/medieval-chess:latest
    ports:
      - "8080:80"
    restart: always
```

## 端口说明

- 映射格式 `8080:80`：左侧 `8080` 是 NAS 宿主端口，右侧 `80` 是容器内端口（固定不要改）。
- 若 8080 被占用（如 qBittorrent 默认端口），把左侧改成 `8081` 等空闲端口。

## 玩法

支持人机对战、双人对战、AI 对决，三种文明阵营、七种战场地图，可选难度与计时。3D 战斗动画较吃 GPU，卡顿可在设置里降低特效。

## 镜像

`heizicao/medieval-chess:latest`（Docker Hub: https://hub.docker.com/r/heizicao/medieval-chess ）
