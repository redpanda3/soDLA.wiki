### 1. 预先定义IO Bundle

如果module比较大，要预先定义IO Bundle，像这样

```scala
class abcIO extends Bundle {
val a = Input(Bool())
val b = Input(Bool())
val c = Output(Bool())
}
class abc extends Module {
val io = IO(new abcIO)

io.c := io.a & io.b
}
```
而不是

```scala
class abc extends Module {
val io = IO(new Bundle {
val a = Input(Bool())
val b = Input(Bool())
val c = Output(Bool())
})

io.c := io.a & io.b
}
```
### 2. RegNext和RegInit/Reg(Bool())配合重复赋值的区别

chisel3有两种定义寄存器方式，第一种是RegNext；另一种是先RegInit或Reg预定义，然后再用":="后接一个变量代表寄存器输入。这里说一下两种有什么不同。以一个shiftregister为例，不多说，上代码：

RegNext的情况

```scala
class SR extends Module {
  val io = IO(new Bundle {
    val in     = Input(UInt(1.W))
    val enable = Input(Bool())
    val out    = Output(UInt(1.W))
  })
  // Register reset to zero
  val r0 = RegNext(io.in)
  val r1 = RegNext(r0)
  val r2 = RegNext(r1)
  val r3 = RegNext(r2)
  io.out := RegNext(r3)
}
```
我得到的电路是如下的

```module cmd127WrapperHelperSR( // @[:@3.2]
  input   clock, // @[:@4.4]
  input   reset, // @[:@5.4]
  input   io_in, // @[:@6.4]
  input   io_enable, // @[:@6.4]
  output  io_out // @[:@6.4]
);
  reg  r0; // @[cmd127.sc 8:19:@8.4]
  reg [31:0] _RAND_0;
  reg  r1; // @[cmd127.sc 9:19:@10.4]
  reg [31:0] _RAND_1;
  reg  r2; // @[cmd127.sc 10:19:@12.4]
  reg [31:0] _RAND_2;
  reg  r3; // @[cmd127.sc 11:19:@14.4]
  reg [31:0] _RAND_3;
  reg  _T_16; // @[cmd127.sc 12:20:@16.4]
  reg [31:0] _RAND_4;
  assign io_out = _T_16;
`ifdef RANDOMIZE_GARBAGE_ASSIGN
`define RANDOMIZE
`endif
`ifdef RANDOMIZE_INVALID_ASSIGN
`define RANDOMIZE
`endif
`ifdef RANDOMIZE_REG_INIT
`define RANDOMIZE
`endif
`ifdef RANDOMIZE_MEM_INIT
`define RANDOMIZE
`endif
`ifdef RANDOMIZE
  integer initvar;
  initial begin
    `ifndef verilator
      #0.002 begin end
    `endif
  `ifdef RANDOMIZE_REG_INIT
  _RAND_0 = {1{$random}};
  r0 = _RAND_0[0:0];
  `endif // RANDOMIZE_REG_INIT
  `ifdef RANDOMIZE_REG_INIT
  _RAND_1 = {1{$random}};
  r1 = _RAND_1[0:0];
  `endif // RANDOMIZE_REG_INIT
  `ifdef RANDOMIZE_REG_INIT
  _RAND_2 = {1{$random}};
  r2 = _RAND_2[0:0];
  `endif // RANDOMIZE_REG_INIT
  `ifdef RANDOMIZE_REG_INIT
  _RAND_3 = {1{$random}};
  r3 = _RAND_3[0:0];
  `endif // RANDOMIZE_REG_INIT
  `ifdef RANDOMIZE_REG_INIT
  _RAND_4 = {1{$random}};
  _T_16 = _RAND_4[0:0];
  `endif // RANDOMIZE_REG_INIT
  end
`endif // RANDOMIZE
  always @(posedge clock) begin
    r0 <= io_in;
    r1 <= r0;
    r2 <= r1;
    r3 <= r2;
    _T_16 <= r3;
  end
endmodule
```
这时候所有的被加上RegNext的变量都暴力地成为d变量的寄存器。值得一提的是，即使是被预先定义的io.out，也被通过一个中间变量T16成为r3下一级寄存器。


```scala
class abc extends Module {
val io = IO(new Bundle {
val a = Input(Bool())
val b = Input(Bool())
val c = Output(Bool())
})

io.c := io.a & io.b
}
```



