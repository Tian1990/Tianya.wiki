Welcome to the Tianya wiki!
远程连接机器时，服务端需要安装openssh-server
ps -e|grep ssh  通过该命令查看是否安装
sudo apt-get install openssh-server

安装android studio
sudo snap install android-studio --classic

wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

安装python相关的工具
sudo apt-get install python3-yaml
sudo apt install python3-pip
python -m pip install --upgrade --user xmltodict

sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 2
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7 3 (权重号)

native编译使用
export SOONG_GEN_CMAKEFILES=1;export SOONG_GEN_CMAKEFILES_DEBUG=1

#编译idegen
mmm development/tools/idegen/
#生成ipr与iml文件
. development/tools/idegen/idegen.sh


切换python
sudo update-alternatives --config python 

ssh-keygen -t ed25519 -C cloudTable

整编前的工具安装命令
sudo apt install git-core libssl-dev libffi-dev gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev libz-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip

sudo apt-get install lib32z1-dev lib32z1

sudo apt install apt-file
sudo apt-file update
sudo apt-file find libncurses.so.5
sudo apt install libncurses5
sudo apt install libncurses*

sudo apt-get update
sudo apt-get install android-sdk-ext4-utils

全编命令：
source ./env.sh dx11_slave && sebuilder all

安装make命令
sudo apt install make


ssh -p 29418 ${gerrit_user}@gerrit.ecarxgroup.com
Dx11:

git clone ssh://tian.xie@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/E04/git-repo.git -b stable ./repository/repo.git
git clone ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/E04/git-repo.git -b stable ./repository/repo.git

ln -f -s ./repository/repo.git/repo ./repo

./repo init -u ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/E04/aosp/platform/manifest.git -b main_dx11_sdk1.7_slave_20240325 -m default.xml --repo-url=ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/E04/git-repo.git --repo-branch=stable

./repo sync --no-tags --no-repo-verify -c -j8

./repo start --all main_dx11_sdk1.7_slave_20240325           e04_sdk1.7_master_dx11main_20230811     

/data/source/Dx11_16/master/scripts/tools/partition/partition.py   修改print 方法  加括号（） python3不报错

source ./env.sh dx11_slave && sebuilder all      （/dx11_master/xe08_slave/xe08_master）

DS11

分支：e04_sdk1.7_slave_ds11_main_20230817   e04_sdk1.7_master_ds11_main_20230817

Lambda

git clone ssh://tian.xie@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/SA8155P_Android_R/quic/la/tools/repo -b caf-stable ./repository/repo.git

./repo init -u ssh://tian.xie@gerrit-dl.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/SA8155P_Android_R/manifest -b qc8155-dhu-plus-androidr-la.1.2.1-cs4 -m default.xml --no-repo-verify --repo-url=ssh://tian.xie@gerrit-dl.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/SA8155P_Android_R/quic/la/tools/repo --repo-branch=caf-stable

qc8155-dhu-plus-androidr-hqx.1.2.1-cs4      master分支
qc8155-dhu-plus-androidr-la.1.2.1-cs4   slave

python dependence lambda

417_cn

./repo init -u ssh://tian.xie@gerrit.ecarxgroup.com:29418/p417-cn/ecarx/manifest -b master_p417_cn -m default-ecarx-cn.xml --repo-url=ssh://tian.xie@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/E04/git-repo.git --repo-branch=stable


E335EU
./repo init -u ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/SA8155S/manifest -b master_e335eu -m default.xml --repo-url=ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/ICVSBG/CHUDC/AP/SA8155P_Android_R/tools/repo.git --repo-branch=caf-stable --no-repo-verify


E371
git clone ssh://tian.xie@gerrit.ecarxgroup.com:29418/UX_OS/repo_new ./repository/repo.git

./repo init -u ssh://tian.xie@gerrit.ecarxgroup.com:29418/UX_OS/AMD_PLATFORM/android-13.0.0_r24_xen/manifests -b master_e371 -m default.xml 
./repo sync -j16
./repo forall -c 'bash /home/ECARX.COM.CN/tian.xie/Documents/e371/pull.sh' # 此脚本对应的内容如下

大众
repo init -u ssh://${gerrit_user}@gerrit.ecarxgroup.com:29418/manifest_repo -b main -m AP/GEILA_IHU/default.xml --no-repo-verify

AOSP
repo:
https://gerrit.googlesource.com/git-repo/
git clone https://gerrit.googlesource.com/git-repo
ln -f -s ./git-repo/repo ./repo

repo init --partial-clone -b main -u https://android.googlesource.com/platform/manifest
repo init --partial-clone -b refs/tags/android-15.0.0_r9 -u https://android.googlesource.com/platform/manifest

list_products
list_releases sdk_car_md_x86_64
list_variants
lunch sdk_car_md_x86_64-ap4a-userdebug

emulator -no-snapshot

更新平台化jar资源
 python VenusModuleDownload
 ./VenusModuleDownload  --platform-version 15

sepolicy:

audit2allow -i log_avc.txt
make selinux_policy

访问远端文件
sshfs tian.xie@10.43.33.118:/ ./remote
ssh tian.xie@10.43.33.118

