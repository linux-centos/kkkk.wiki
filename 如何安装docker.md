| 版本号 | 修改时间   | 修改人 | 修改内容   |
|--------|------------|--------|------------|
| v0.1   | 2018/10/14 | 刘根   | 安装docker |
### **安装docker环境** ###
```
[root@lg ~]# cat /etc/redhat-release 
CentOS Linux release 7.5.1804 (Core) 
[root@lg ~]# uname -r
3.10.0-514.26.2.el7.x86_64
[root@lg ~]# uname -m 
x86_64
```
### **yum配置** ###
```
mv /etc/yum.repos.d/* /tmp
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
wget -O /etc/yum.repos.d/epel.repo http://mirrors.aliyun.com/repo/epel-7.repo
wget -O /etc/yum.repos.d/docker-ce.repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```
### **下载配置** ###
```
yum install -y docker-ce
systemctl start docker

- 查看docker安装版本号
docker version
```
### **配置 配置文件** ###
```
echo "DOCKER_OPTS=\"\$DOCKER_OPTS --registry-mirror=http://f2d6cb40.m.daocloud.io\"" | sudo tee -a /etc/default/docker
echo "net.ipv4.ip_forward=1" >>/usr/lib/sysctl.d/00-system.conf
systemctl restart network
touch /etc/docker/daemon.json
cat >/etc/docker/daemon.json<<'EOF'
{
"registry-mirrors": ["https://registry.docker-cn.com"]
}
EOF
###  启动docker服务

systemctl restart docker.service
### 把docker加入开机自启动中 防止服务器意外关机 

systemctl enable docker

```

