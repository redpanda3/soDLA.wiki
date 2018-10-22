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

