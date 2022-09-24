euserv免费小鸡+warp添加ipv4，v2+ws+tls+cf自选ip

毕竟是免费，速度不是很理想，多次测试，速度最快还不到20M，也只能当做是备用了。



推荐使用centos7，其他系统多多少少都有很多问题。

安装warp：
安装wireguard

yum update -y
yum install yum-utils epel-release
yum-config-manager --setopt=centosplus.includepkgs=kernel-plus --enablerepo=centosplus --save
sed -e 's/^DEFAULTKERNEL=kernel$/DEFAULTKERNEL=kernel-plus/' -i /etc/sysconfig/kernel
yum install kernel-plus wireguard-tools

# 重启一次
reboot
安装go


cd /tmp && wget https://dl.google.com/go/go1.13.4.linux-amd64.tar.gz && tar zvxf go1.13.4.linux-amd64.tar.gz &&  mv go /opt/go1.13.4 &&  ln -s /opt/go1.13.4/bin/go /usr/local/bin/go

# 查看版本
go version
安装wireguard-go

yum install make -y

cd /usr/local/src && wget https://git.zx2c4.com/wireguard-go/snapshot/wireguard-go-0.0.20191012.tar.xz && tar xvf wireguard-go-0.0.20191012.tar.xz && cd wireguard-go-0.0.20191012

make

cp wireguard-go /usr/local/bin

# 查看版本
wireguard-go --version
配置wgcf 生成wireguard KEY
wg genkey | tee private key | wg pubkey > publickey
编辑 /lib/systemd/system/wg-quick@.service，在“Environment=WG_ENDPOINT_RESOLUTION_RETRIES=infinity ”这行的下方，插入一行:

Environment=WG_I_PREFER_BUGGY_USERSPACE_TO_POLISHED_KMOD=1
执行：

ln -s /usr/bin/resolvectl /usr/local/bin/resolvconf

ln -sf /lib/systemd/system/systemd-resolved.service /etc/systemd/system/dbus-org.freedesktop.resolve1.service
安装wgcf

#修改DNS64
vim /etc/resolv.conf
# 在最前面添加
nameserver 2a0b:f4c0:4d:53::1
nameserver 2a01:4f8:221:2d08::213

#下载wgcf
wget -O wgcf https://github.com/ViRb3/wgcf/releases/download/v2.2.2/wgcf_2.2.2_linux_amd64

chmod +x wgcf

mv wgcf /usr/bin/
生成wgcf配置文件:

# 注册warp账号，生成配置文件wgcf-account.toml
wgcf register
# 生成Wire­Guard配置文件wgcf-profile.conf
wgcf generate
修改Wire­Guard配置文件wgcf-profile.conf：

nano wgcf-profile.conf
# 修改dns，默认使用1.1.1.1不好用
DNS = 2620:fe::10,2001:4860:4860::8888,2606:4700:4700::1111
修改配置文件wgcf-profile.conf中的[Peer],只有ipv6的小鸡，添加的是ipv4支持，解锁netflix也就是用的是ipv4。

[Peer]
PublicKey = bmXOC+F1FxEMF9dyiK2H5/1SUtzH0JuVo51h2wPfgyo=
AllowedIPs = 0.0.0.0/0
Endpoint = [2606:4700:d0::a29f:c001]:2408
优先使用 ipv4网络:

# 修改配置
nano /etc/gai.conf

# 添加
label ::1/128 0
label ::/0 1
label 2002::/16 2
label ::/96  3
label ::ffff:0:0/96 4
precedence ::1/128 50
precedence ::/0 40
precedence 2002::/16 30
precedence ::/96  20
precedence ::ffff:0:0/96 100
启用WireGuard网络接口：
# Wire­Guard 配置文件复制到 /etc/wireguard/ 并命名为 wgcf.conf
cp wgcf-profile.conf /etc/wireguard/wgcf.conf

# 开机自起
systemctl enable wg-quick@wgcf
systemctl start wg-quick@wgcf

# 删除之前添加的DNS64
vim /etc/resolv.conf

# 验证
ping ipv4.google.com
安装v2ray，已经添加了ipv4网络，因此使用官方脚本即可安装。
wget -O go.sh https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh
bash go.sh
安装证书。
cf添加AAAA记录到你的小鸡，先不要点亮那朵云，配置好之后可以点亮。

yum install -y nginx certbot python-certbot-nginx

#申请证书，输入你的域名。
certbot --nginx --agree-tos --no-eff-email --email xxxx@gmail.com
修改nginx配置/etc/nginx/nginx.conf
找到：

location / {
        }
修改为：

location /zsxwz { //可以自定义一个路径，必需和v2ray配置文件一样
if ($http_upgrade != "websocket") {
          return 404;
      }
      proxy_redirect off;
      proxy_pass http://127.0.0.1:8012; //可以自定义一个端口，必需和v2ray配置文件一样
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
修改后，测试一下：

nginx -t
7.v2配置文件： 生成一个随机文件： cat /proc/sys/kernel/random/uuid

修改v2ray配置文件/usr/local/etc/v2ray/config.json 一个vless+ws简单配置参考，如果想要使用vmess或者其他协议，自己配置即可，如果不知道怎么搞，可以参考模板： https://github.com/v2fly/v2ray-examples

{
    "log": {
        "loglevel": "warning"
    },
    "inbounds": [
        {
            "port": 8012, //自定义端口
            "listen": "127.0.0.1",
            "protocol": "vless",
            "settings": {
                "clients": [
                    {
                        "id": "0c205e94-619e-41f0-9003-bebd3805134f", //随机生成的uuid
                        "level": 0
                    }
                ],
                "decryption": "none"
            },
            "streamSettings": {
                "network": "ws",
                "security": "none",
                "wsSettings": {
                    "path": "/zsxwz" //自定义路径
                }
            }
        }
    ],
    "outbounds": [
        {
      "protocol": "freedom",
      "settings": {
        "domainStrategy": "UseIP"
      }     
    },
    {
      "tag": "block",
      "protocol": "blackhole"
    }
    ]
}
使用jq查看json错误。

yum install -y jq

jq . /usr/local/etc/v2ray/config.json
测试：

v2ray test
启动:
systemctl enable nginx
systemctl enable v2ray

# 重启
reboot
其他:

没有速度就自选ip。。。 https://github.com/XIU2/CloudflareSpeedTest/releases

至于v2ray客户端配置，就不用多说了。。。 host就是自选ip 端口就是443

eserv自动续期脚本： https://github.com/CokeMine/EUserv_extend