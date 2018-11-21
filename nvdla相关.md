### 1. clock的习惯

clock的相关信号：

clk，reset, enable power gating。这里reset一般是零触发。

还有一个信号是enable power gating，power gating的module在lib里。

什么时候添加reset? 

在nvdla1的版本里，reset信号一般只在valid或是enable相关的信号中，而不出现在data或是address相关的信号。

而在v2版本里，分为两种情况，一种是retime，这种情况默认不要reset的。另一种情况是flop，这种情况一律默认加reset，如果是-norst，那就是不要的。

总结一下，如果是data信号，一律不要加reset。address信号，可以加或不加。enable或valid信号，一律加reset。


### 2. ping-pong register

ping-pong reg 有两个dual和一个single构成，dual和single的作用都是给定一个地址的offset，返回一个设置功能的data（nvdla1和nvdla2的解码格式有点不同，要注意）。现在还在写，感觉它的出现频率特别多。