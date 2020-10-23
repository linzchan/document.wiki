# 查看磁盘大小
```
du -sh
```

# 文件传输
```
rz 上传
sz 下载
```

# 文件解压缩
-c ：新建打包文件<br>
-t ：查看打包文件的内容含有哪些文件名<br>
-x ：解打包或解压缩的功能，可以搭配-C（大写）指定解压的目录，注意-c,-t,-x不能同时出现在同一条命令中<br>
-j ：通过bzip2的支持进行压缩/解压缩<br>
-z ：通过gzip的支持进行压缩/解压缩<br>
-v ：在压缩/解压缩过程中，将正在处理的文件名显示出来<br>
-f filename ：filename为要处理的文件<br>
-C dir ：指定压缩/解压缩的目录dir<br>

```
压缩：tar -zcv -f filename.tar.bz2 要被处理的文件或目录名称
查询：tar -ztv -f filename.tar.bz2
解压：tar -zxv -f filename.tar.bz2 -C 欲解压缩的目录
```

# 文件和目录
```
cd /home 进入 '/ home' 目录' <br>
cd .. 返回上一级目录 <br>
cd ../.. 返回上两级目录 <br>
cd 进入个人的主目录 <br>
cd ~user1 进入个人的主目录 <br>
cd - 返回上次所在的目录 <br>
pwd 显示工作路径 <br>
ls 查看目录中的文件 <br>
ls -F 查看目录中的文件 <br>
ls -l 显示文件和目录的详细资料 <br>
ls -a 显示隐藏文件 <br>
ls *[0-9]* 显示包含数字的文件名和目录名 <br>
tree 显示文件和目录由根目录开始的树形结构<br>
lstree 显示文件和目录由根目录开始的树形结构<br>
mkdir dir1 创建一个叫做 'dir1' 的目录' <br>
mkdir dir1 dir2 同时创建两个目录 <br>
mkdir -p /tmp/dir1/dir2 创建一个目录树 <br>
rm -f file1 删除一个叫做 'file1' 的文件' <br>
rmdir dir1 删除一个叫做 'dir1' 的目录' <br>
rm -rf dir1 删除一个叫做 'dir1' 的目录并同时删除其内容 <br>
rm -rf dir1 dir2 同时删除两个目录及它们的内容 <br>
mv dir1 new_dir 重命名/移动 一个目录 <br>
cp file1 file2 复制一个文件 <br>
cp dir/* . 复制一个目录下的所有文件到当前工作目录 <br>
cp -a /tmp/dir1 . 复制一个目录到当前工作目录 <br>
cp -a dir1 dir2 复制一个目录 <br>
ln -s file1 lnk1 创建一个指向文件或目录的软链接 <br>
ln file1 lnk1 创建一个指向文件或目录的物理链接 <br>
touch -t 0712250000 file1 修改一个文件或目录的时间戳 - (YYMMDDhhmm) <br>
```