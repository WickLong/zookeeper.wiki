### 1， 拉取zookeeper镜像

命令：docker pull zookeeper

### 2，三台虚拟机分别创建/usr/docker/zk/conf 和 /usr/docker/zk/data目录

命令：mkdir -p /usr/docker/zk/conf   /usr/docker/zk/data

### 3，三台虚拟机/usr/docker/zk/conf下放zoo.cfg 

1）创建文件：touch /usr/docker/zk/conf/zoo.cfg

2）打开文件：vim /usr/docker/zk/conf/zoo.cfg 
_若vim未安装则先执行命令：sudo yum install vim_


3）文件内容如下（IP参照个人主机IP）

clientPort=2181
dataDir=/data
dataLogDir=/data/log
tickTime=2000
initLimit=5
syncLimit=2
autopurge.snapRetainCount=3
autopurge.purgeInterval=0
maxClientCnxns=60
server.0=192.168.46.132:2888:5888
server.1=192.168.46.133:2888:5888
server.2=192.168.46.135:2888:5888

### 4,三台虚拟机分别在/usr/docker/zk/data下放myid文件，内容分别为
` 第一个节点 (192.168.46.132)
0
 第二个节点 (192.168.46.133)
1
第三个节点 (192.168.46.135)
2
`
1）创建myid文件：vim /usr/docker/zk/data/myid

### 5,三个节点依次执行
docker run -d -p 2181:2181 --restart unless-stopped --net host -v /usr/docker/zk/data:/data -v /usr/docker/zk/conf:/conf --name zk docker.io/zookeeper

### 6，进入容器，检查状态
docker exec -it 容器id /bin/bash         #进入容器
zkServer.sh status                       #查看状态

