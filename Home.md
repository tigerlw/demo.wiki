Welcome to the demo wiki!

|name|age|
|:----|:---|
|liuwei|30|



CREATE USER 'tpss_dwh'@'10.7.%' IDENTIFIED BY 'tpss_dwhusercmRzQDIwMTY=';

grant select,insert,update,delete on tpss_dwh.* to tpss_dwh@'10.7.%' identified by 'tpss_dwhusercmRzQDIwMTY=';

flush privileges;

https://github.com/xubinux/xbin-store

