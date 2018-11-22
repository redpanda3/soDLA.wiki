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

另一种是这个，预先定义一个寄存器RegInit()/Reg(), RegInit是在reset下有初值的，Reg是没有的
```scala
class SR2 extends Module {
  val io = IO(new Bundle {
    val in     = Input(UInt(1.W))
    val enable = Input(Bool())
    val out    = Output(UInt(1.W))
  })
  // Register reset to zero
  val r0 = Reg(Bool())
  val r1 = Reg(Bool())
  val r2 = Reg(Bool())
  val r3 = Reg(Bool())
  io.out := Reg(Bool())
  r0 := io.in
  r1 := r0
  r2 := r1
  r3 := r2
  io.out := r3
}
```
生成电路如下
```
module cmd129WrapperHelperSR2( // @[:@3.2]
  input   clock, // @[:@4.4]
  input   reset, // @[:@5.4]
  input   io_in, // @[:@6.4]
  input   io_enable, // @[:@6.4]
  output  io_out // @[:@6.4]
);
  reg  r0; // @[cmd129.sc 8:15:@8.4]
  reg [31:0] _RAND_0;
  reg  r1; // @[cmd129.sc 9:15:@9.4]
  reg [31:0] _RAND_1;
  reg  r2; // @[cmd129.sc 10:15:@10.4]
  reg [31:0] _RAND_2;
  reg  r3; // @[cmd129.sc 11:15:@11.4]
  reg [31:0] _RAND_3;
  assign io_out = r3;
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
  end
`endif // RANDOMIZE
  always @(posedge clock) begin
    r0 <= io_in;
    r1 <= r0;
    r2 <= r1;
    r3 <= r2;
  end
endmodule
```
这时候你会发现，io.out不是应该被r3驱动吗？怎么io.out成为wire连接到r3了？因为io.out已经被定义过了，所以，再次被定义为寄存器的时候，是被pass过去的，而直接连到r3。

现在，我们对上边的电路再修改一下，把r3先被定义为wire，再被定义为Reg，再用:=赋值

```
class SR2 extends Module {
  val io = IO(new Bundle {
    val in     = Input(UInt(1.W))
    val enable = Input(Bool())
    val out    = Output(UInt(1.W))
  })
  // Register reset to zero
  val r0 = Reg(Bool())
  val r1 = Reg(Bool())
  val r2 = Reg(Bool())
  val r3 = Wire(Bool())
  r3 := Reg(Bool())    
  io.out := Reg(Bool())
  r0 := io.in
  r1 := r0
  r2 := r1
  r3 := r2
  io.out := r3
}
```
这时候r3和io.out都是被先前定义过的
```
module cmd131WrapperHelperSR2( // @[:@3.2]
  input   clock, // @[:@4.4]
  input   reset, // @[:@5.4]
  input   io_in, // @[:@6.4]
  input   io_enable, // @[:@6.4]
  output  io_out // @[:@6.4]
);
  reg  r0; // @[cmd131.sc 8:15:@8.4]
  reg [31:0] _RAND_0;
  reg  r1; // @[cmd131.sc 9:15:@9.4]
  reg [31:0] _RAND_1;
  reg  r2; // @[cmd131.sc 10:15:@10.4]
  reg [31:0] _RAND_2;
  assign io_out = r2;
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
  end
`endif // RANDOMIZE
  always @(posedge clock) begin
    r0 <= io_in;
    r1 <= r0;
    r2 <= r1;
  end
endmodule
```
结果就是，io.out直接被接到了r2。

如何解决上述的问题？很简单，如果你想用RegInit给io.out定义一个reset下的初值的话，再定义一个r4

```
class SR2 extends Module {
  val io = IO(new Bundle {
    val in     = Input(UInt(1.W))
    val enable = Input(Bool())
    val out    = Output(UInt(1.W))
  })
  // Register reset to zero
  val r0 = RegInit(false.B)
  val r1 = RegInit(false.B)
  val r2 = RegInit(false.B)
  val r3 = RegInit(false.B)
  val r4 = RegInit(false.B)    
  r0 := io.in
  r1 := r0
  r2 := r1
  r3 := r2
  r4 := r3
  io.out := r4
}

```

得到的电路

```
module cmd133WrapperHelperSR2( // @[:@3.2]
  input   clock, // @[:@4.4]
  input   reset, // @[:@5.4]
  input   io_in, // @[:@6.4]
  input   io_enable, // @[:@6.4]
  output  io_out // @[:@6.4]
);
  reg  r0; // @[cmd133.sc 8:19:@8.4]
  reg [31:0] _RAND_0;
  reg  r1; // @[cmd133.sc 9:19:@9.4]
  reg [31:0] _RAND_1;
  reg  r2; // @[cmd133.sc 10:19:@10.4]
  reg [31:0] _RAND_2;
  reg  r3; // @[cmd133.sc 11:19:@11.4]
  reg [31:0] _RAND_3;
  reg  r4; // @[cmd133.sc 12:19:@12.4]
  reg [31:0] _RAND_4;
  assign io_out = r4;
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
  r4 = _RAND_4[0:0];
  `endif // RANDOMIZE_REG_INIT
  end
`endif // RANDOMIZE
  always @(posedge clock) begin
    if (reset) begin
      r0 <= 1'h0;
    end else begin
      r0 <= io_in;
    end
    if (reset) begin
      r1 <= 1'h0;
    end else begin
      r1 <= r0;
    end
    if (reset) begin
      r2 <= 1'h0;
    end else begin
      r2 <= r1;
    end
    if (reset) begin
      r3 <= 1'h0;
    end else begin
      r3 <= r2;
    end
    if (reset) begin
      r4 <= 1'h0;
    end else begin
      r4 <= r3;
    end
  end
endmodule
```
这时候io.out和r4连接，r4的reset初值是false。

这里还有一种常见的错误是已经预先定义了Reg(), 后边再次一个:=RegNext(), 这时候会变成两个delay的。

### 3. 杂七杂八 11/21/2018

自定义时钟的时候，要用RawModule，而不是Module。

下降触发的时候，用with((!io.your_clock.asUInt.toBool).asClock)。

当判断位宽小的信号 === 位宽大的信号，firrtl会自动进行位宽补齐判断。例如 "b1".asUInt(2.W) === "b1".asUInt(3.W), 此时firrtl自动补齐一位进行判断。

两种计算形式，UInt域计算和SInt域计算，它们之间不能混合计算。

代码写得越精简，写出bug的几率越小（4-7行一个bug，很正常）。

定义memory的时候，不能在RawModule下。







