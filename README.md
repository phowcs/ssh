# ssh
detail in ssh

本产品主要介绍ssh登陆过程是如何实现的。一般来说，ssh登陆有2种方式

1）用户/密码登陆

2）publickey登陆

而每种登陆方式都至少存在以下2中情况：

1）域

2）非域

因此衍生出4种不同的情况。本产品将详细介绍这4种情况下，ssh登陆是如何实现的。ssh登陆过程中遇到的加密部分，本产品都会逐一介绍。郑重声明，本产品的内容仅作学习用途。

目录：

1.实验1_ssh测试_password认证部分_非ad域账号

2.实验2_ssh测试_password认证部分_ad域帐号

3.实验3_ssh测试_publickey认证部分_非ad域账号

4.实验4_ssh测试_publickey认证部分_ad域帐号

5.附录1_exchange_key_init_分析

6.附录2_exchange_key_init_分析_2

7.附录3_openssh6.7编译安装

8.附录4_openssh8.2编译安装

9.附录5_ssh调试技巧

详细请参考  ： https://vallenmartin.gumroad.com/l/aaqri65
