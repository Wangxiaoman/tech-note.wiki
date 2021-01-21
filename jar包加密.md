## 目标
1. 对代码进行加密，防止泄露
2. 对于代码无侵入
3. 处理方式简便

## 加密工具
* 经过调研，xjar可以满足以上的需求（https://github.com/core-lib/xjar）
* 具体步骤按照github上的步骤操作即可
* 需要有golang的环境

## 加密过程
* 项目中引入maven的依赖
* 将原服务打成jar包，放到指定位置
* 对于jar包进行加密
```
import io.xjar.XCryptos;
     
public class JarEncryption {
    public static void main(String[] args) throws Exception {
        XCryptos.encryption()
                .from("/xxxx/xxxx/target/a.jar")
                .use("xxxx")
                .to("/xxxx/xxxx/target/a-x.jar");
        System.out.println("success");
    }
}
```
* 生成加密之后的jar包同目录下回出现xjar.go的文件，对其进行build
```
go build xjar.go
```
* build之后，会生成可执行文件xjar
* 启动加密jar包
```
xjar java -jar a-x.jar --server.port=7106 --spring.profiles.active=dev
```
* 大功告成 ~