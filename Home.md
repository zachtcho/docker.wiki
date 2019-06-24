### Redhat

Red Hat Developer Subscription:
1. 2018/04/28 - 2019/04/28
2. 2019/04/29 - 2020/04/28

Download .iso image (7.6)

Burn to DVD

Install on a Bare Metal NB

*  Server with GUI
*  Forgot to disable KDump
*  ZachRHEL76.localdomain
*  2019/04/27 notes for credential
*  register the system
*  install the latest updates
*  Enable additional software repositories

  \# subscription-manager repos --enable rhel-server-rhscl-7-rpms  
  (The RHSCL repository includes the both Red Software Collections as well as Red Hat Developer Toolset (DTS).)

  \# subscription-manager repos --enable rhel-7-server-optional-rpms  
  (The Optional RPMs repository includes a number of development packages.)

* **Subscribe to the Extras channel/repo**

 \# subscription-manager repos --enable rhel-7-server-extras-rpms  
 (Needed for **$ sudo yum install docker**)

### docker docs

/usr/bin/docker-current run --help

Refer to: Get Docker EE for Red Hat Enterprise Linux
(https://docs.docker.com/install/linux/docker-ee/rhel/)  
...  
3. Start Docker:  
**$ sudo systemctl start docker**

$ docker run hello-world  
(https://docs.docker.com/get-started/)

$ docker run ubuntu:10.04 /bin/echo 'Hello world'  
$ docker run centos:6.6 /bin/ps

References:
* 淺談輕量化的虛擬技術 - Docker容器
(http://www.cc.ntu.edu.tw/chinese/epaper/0036/20160321_3611.html)
* 門外漢的Docker 小試身手by caterpillar | CodeData
(http://www.codedata.com.tw/social-coding/docker-layman-abc/)

### To Do
* Docker CE for MacOS
* Get started
(https://docs.docker.com/get-started/, 6 parts, and an overview)
* RPi


