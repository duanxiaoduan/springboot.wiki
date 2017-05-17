#!/bin/bash
#
#需在宿主目录（home）下创建一个ceshi(本博客用的是该文件名)，然后将服务生成的.tar.gz文件，
#复制到该目录下，并将该代码复制到该目录下的makefile文件里。。执行sh makefile就可以将服务解压到一个叫result的文集夹下，并启动所有的服务
wks=/home/kuaitu/cesh
target=$wks/result
clear
#echo wks=$wks
pkill -9 java
ps aux | grep "dubbo-.\..\..\.jar" | awk '{pwint $2}'| while read i; do echo "kill -9 $i";kill -9 $i; done

i=0

cd $wks
#pwd
#gzs=`find -name *.gz | grep tar | sort `
gzs=`find  *.gz | grep tar `
#echo $gzs
cd $wks
if [ -d result ]
    then
rm -rf result
mkdir result
    else
        mkdir  result
fi

for gz in $gzs; do
if [ $i -gt 0 ] ;then
    echo
    echo
    echo
fi
    echo ">>>>>>>>>>>>>>>>>正在解压 $gz 到$target"
    #pwd
    bn=`basename $gz`
    #if[ -d  "$bn" ]; then
#    echo -n "delete $bn ?"
#        read cmd
#        rm -fr "$bn"
#    fi

      tar zxf $gz -C ./result/
    echo
    echo "$gz 解压完成"
    cd result/
     dn=` basename $gz | awk -F'-' '{print $1}'`
    let i+=1
    echo
   echo "正在启动第$i个服务【$gz】"
#    cat $dn/conf/*
    $dn/bin/start.sh
    echo
    echo "第$i个服务已经启动【$gz】"
    cd ..

    
done