## OpenTiny部署/开发环境

OpenTiny主要为前端类型项目，非系统层级的二进制运行软件，而是运行在浏览器/Node等环境中。

OpenTiny下的项目部署运行环境分为三类:
* 前端项目：(主要),前端项目部署后运行在浏览器，在chromium内核浏览器中都能正常运行。在开发态主要依赖Nodejs/NPM。
* Node.js项目：(少量)：开发和部署都运行在Node.js环境中。
* JAVA项目：(少量)：开发和部署都运行在JAVA虚拟机中。

OpenTiny项目主要依赖chromium内核浏览器、Node.js/NPM、JAVA虚拟机环境，经查询chromium内核浏览器、Node.js/NPM、JAVA虚拟机也都已经支持RISC-V平台。

## 证明依据

下面是证明依据：

### Chromium
在Chromium中可以看到 RISC-V 专用构建配置：

https://chromium.googlesource.com/chromium/src/build/config/+/master/riscv.gni

![](https://github.com/user-attachments/assets/828a59f1-d134-4f7e-84eb-8a1b6ebba992)

Chromium 的 RISC-V CI 跟踪问题：

https://issues.chromium.org/issues/327877730

这些证据说明 Chromium 源码和构建系统已经识别、适配 riscv64。

### Nodejs/NPM

Node.js 官方可以看到支持平台列表中包含了RISC-V：

[https://github.com/nodejs/node/blob/main/BUILDING.md](https://github.com/nodejs/node/blob/main/BUILDING.md)

![](https://github.com/user-attachments/assets/4421336e-1cd1-4ba8-bb65-1c46883e795b)

Nodejs包含NPM，也即说明Nodejs/NPM支持RISC-V。

### JAVA

OpenJDK 已经将 Linux/RISC-V 64 位端口合入主线，从 JDK 19 开始提供。

直接证据地址：

OpenJDK 官方 JEP 422：Linux/RISC-V Port

[https://openjdk.org/jeps/422](https://openjdk.org/jeps/422)

![](https://github.com/user-attachments/assets/4a02d723-54a3-4c1c-a79a-269c54d3a57d)

页面明确写明：

将 JDK 移植到 Linux/RISC-V；
支持 64 位 RISC-V；
目标配置是 RV64GV，即 RV64IMAFDV；
该 JEP 在 JDK 19 中交付。

OpenTiny JAVA项目在JDK 17以上版本都能正常运行。说明

## 总结

OpenTiny项目主要依赖chromium内核浏览器、Node.js/NPM、JAVA虚拟机环境，经查询chromium内核浏览器、Node.js/NPM、JAVA虚拟机也都已经支持RISC-V平台。也即OpenTiny支持RISC-V。
