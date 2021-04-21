# 内存清理	
"systemctl stop kubelet
systemctl stop kubelet.service
echo 1 > /proc/sys/vm/drop_caches
echo 2 > /proc/sys/vm/drop_caches
echo 3 > /proc/sys/vm/drop_caches
"	


		
# 关闭kube服务	
"systemctl stop kube-apiserver.service
systemctl stop kubelet
systemctl stop apiserver.serice
systemctl stop kube-controller-manager.service
systemctl stop kube-scheduler.service
systemctl stop kubelet.service
systemctl stop kube-controller-manager.service
systemctl stop kube-proxy.service
"	
		
# 防火墙	
"systemctl status firewalld
service firewalld stop"	
		
# 解压	
tar -xvf FileName.tar 	
tar -cvf FileName.tar DirName 	
		
# 网络	
service network restart	重启网络
netstat -tunlp |grep 端口号	显示网络状态
lsof -i:8899     	查看端口信息
		
# 大文件查看	
find -type f -size +1000M  -print0 | xargs -0 du -h	查看大文件
df -hl	查看空间
		
# 显卡	
watch -n 10 nvidia-smi	
nvidia-smi	

# 进程列表 
top/htop

# 内存查看 
free -m

# 端口占用 
lsof -i:8899 

# 进程查杀 
kill -9 PID

# 新建用户 
useradd XX

# 删除用户 
userdel 删除用户，
userdel只能删除用户，并不会删除相关的目录文件。userdel -r 可以删除用户及相关目录。 

# Linux给普通用户赋读写权限(root用户下操作)
chown -R name:group 文件或者目录

# 搜索文件
find 目录 -name 文件关键字
# 在文件中搜索关键字,显示所在行数
grep -n 'yx' 文件路径+文件名

#查看目录大小
du -h -x --max-depth=1  路径
