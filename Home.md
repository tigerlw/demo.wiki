Welcome to the demo wiki!

|name|age|
|:----|:---|
|liuwei|30|



CREATE USER 'tpss_dwh'@'10.7.%' IDENTIFIED BY 'tpss_dwhusercmRzQDIwMTY=';

grant select,insert,update,delete on tpss_dwh.* to tpss_dwh@'10.7.%' identified by 'tpss_dwhusercmRzQDIwMTY=';

flush privileges;

https://github.com/xubinux/xbin-store

https://developer.amazonservices.com



mkfs -t xfs /dev/xvdf

sudo mount -t xfs /dev/xvdf /data

dd if=/dev/xvda of=/dev/xvdf


sudo parted /dev/xvdf1 print

sudo mount -t xfs /dev/xvdf /home/ec2-user

dumpe2fs -h /dev/xvdf

/dev/xvdf: UUID="1913d690-304a-48e5-b762-874367372742" TYPE="xfs"

https://www.zhihu.com/question/36295535

