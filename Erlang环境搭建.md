Based on `CentOS_7.0_X64`

### 环境依赖
```
yum -y install make gcc gcc-c++ kernel-devel m4 ncurses-devel openssl-devel unixODBC-devel
```
### 首先下载资源
```
wget http://erlang.org/download/otp_src_20.0.tar.gz
```
### 解压
```
tar -xzvf otp_src_20.0.tar.gz
```
### 安装Erlang
```
cd otp_src_20.0

mkdir /usr/local/erlang

./configure  --prefix=/usr/local/erlang --enable-smp-support  --enable-threads  --enable-sctp --enable-kernel-poll --enable-hipe  --with-ssl --without-javac

make && make install
```
### 创建链接
```
ln -s /usr/local/erlang/bin/erl /usr/local/bin/erl
```
### 测试
```
erl
```
### rebar 环境配置
```
git clone https://github.com/erlang/rebar3.git
cd rebar3
./bootstrap
```