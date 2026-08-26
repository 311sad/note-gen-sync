使用stream load方式

curl --location-trusted -u root:your_password \

    -H "Expect:100-continue" \

    -H "column_separator:," \

    -H "format:csv" \

    -H "skip_lines:1" \

    -T /path/to/your/data.csv \

    -XPUT [http://127.0.0.1:8030/api/your_database/qianchuan_pc_product_dimension_report/_stream_load](http://127.0.0.1:8030/api/your_database/qianchuan_pc_product_dimension_report/_stream_load)

> 参数详细解析：
>
> -u root:your_password：你的 Doris 数据库用户名和密码。
>
> -H "Expect:100-continue"：必填项。由于文件可能很大，这告诉 Doris 先验证请求头是否合法，合法后再传输文件体，避免浪费带宽。
>
> -H "column_separator:,"：指定 CSV 文件的列分隔符，通常是逗号。如果 DBeaver 导出时使用了其他字符（如制表符 \t），请在此处修改。
>
> -H "format:csv"：显式声明传入的数据格式为 CSV。
>
> -H "skip_lines:1"：非常关键。因为 DBeaver 导出的 CSV 文件第一行通常是表头（列名），加上这个参数可以跳过第一行，防止将其作为数据插入报错。
>
> -T /path/to/your/data.csv：指定你本地 CSV 文件的绝对或相对路径。
>
> [http://127.0.0.1:8030/.../_stream_load](http://127.0.0.1:8030/.../_stream_load)：目标导入地址。127.0.0.1 替换为你的 FE 节点 IP；8030 替换为 FE 的 HTTP 端口（注意：不是 DBeaver 连接用的 MySQL 协议端口 9030）；your_database 替换为目标数据库名。

```shell
curl.exe --location-trusted -u 'api_account:P@ssw0rd' `
-H "Expect:100-continue" `
-H "column_separator:," `
-H "format:csv" `
-H "skip_lines:1" `
-T "C:\Users\13085\qianchuan_pc_product_dimension_report_202608121424.csv" `
-XPUT http://selectdb-cn-l3m4vag6001-public.selectdbfe.rds.aliyuncs.com:8030/api/datacenter/qianchuan_pc_product_dimension_report/_stream_load
```

在shell上运行该代码，返回curl: (56) Recv failure: Connection was reset

请求IP不是目标网点的白名单，被阻止

&nbsp;