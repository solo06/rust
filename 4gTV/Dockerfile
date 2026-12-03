# syntax=docker/dockerfile:1
#
# 4GTV 串流代理 —— 容器镜像
#
# 设计要点：
#  1. 仓库里的二进制是**静态链接**（amd64 实测无 PT_INTERP），所以用 alpine 就够，不需要 glibc
#  2. 原版 4gtv.sh 依赖 systemd（8 处 systemctl）并写 /etc/systemd/system，容器里不适用：
#     这里直接 ENTRYPOINT 跑二进制，行为完全等价（原地 systemd 单元的 ExecStart 就是它）
#  3. 端口/隐藏路径来自环境变量（对照 4gtv.sh 生成的 /opt/4gtv/env：PORT= / BASE_PATH=）
#  4. /opt/4gtv 必须持久化：管理密钥 4gtv_admin_key.txt、频道数据、配置都在这里
#
FROM alpine:3.20

ARG TARGETARCH=amd64

LABEL org.opencontainers.image.title="4gtv" \
      org.opencontainers.image.description="4GTV 串流代理 + Web 管理面板（TS 代理 / M3U8 转发 / 302 重定向）" \
      org.opencontainers.image.source="https://github.com/solo06/rust"

RUN addgroup -g 1000 -S 4gtv \
 && adduser  -u 1000 -S -G 4gtv -h /opt/4gtv 4gtv \
 && mkdir -p /opt/4gtv \
 && chown -R 4gtv:4gtv /opt/4gtv

WORKDIR /opt/4gtv

# 按目标架构挑二进制；arm64 之外不做兜底，宁可构建失败也不要悄悄推个跑不起来的镜像
COPY --chown=4gtv:4gtv 4gtv-linux-${TARGETARCH} /opt/4gtv/4gtv
RUN chmod 0755 /opt/4gtv/4gtv \
 && head -c 4 /opt/4gtv/4gtv | od -An -tx1 | tr -d ' \n' | grep -qi '^7f454c46$' \
 && echo "ELF 头校验通过（$(head -c 5 /opt/4gtv/4gtv | od -c | head -1)）"

ENV PORT=8080 \
    BASE_PATH=

USER 4gtv
VOLUME ["/opt/4gtv"]
EXPOSE 8080

# 二进制自己会读 PORT / BASE_PATH 环境变量；容器退出即服务停止，交给 Docker 的 restart 策略
ENTRYPOINT ["/opt/4gtv/4gtv"]
