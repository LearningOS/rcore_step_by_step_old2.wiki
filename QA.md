### 解决：rust-lld:-error:-undefined-symbol:-abort
问题原因:riscv版本的最小化内核在禁用了std之后,可能会出现依赖符号abort缺失的情况，需要手动添加abort函数。  
解决方法:手动添加abort函数  
```
// main.rs
#[no_mangle]
pub extern fn abort() {
    panic!("abort!");
}
```


### 解决：panic-at-'kernel-mapping-failed:-pageAlredyMapped'
将 main.rs 中的 **pub extern "C" fn main()** 改为 **pub extern "C" fn _start()**。

> 适用于 Linux 和 MacOS ，未在 Windows 中测试。

### 解决：Error-when-executing-"cargo-xbuild---target-x86_64-blog_os
执行
```
cargo xbuild --target x86_64-blog_os.json
```

出现错误
```
error: failed to resolve patches for `https://github.com/rust-lang/crates.io-index`

Caused by:
  failed to load source for a dependency on `rustc-std-workspace-core`

Caused by:
  Unable to update /Users/.../.rustup/toolchains/nightly-x86_64-apple-darwin/lib/rustlib/src/rust/src/tools/rustc-std-workspace-core

Caused by:
  failed to read `/Users/.../.rustup/toolchains/nightly-x86_64-apple-darwin/lib/rustlib/src/rust/src/tools/rustc-std-workspace-core/Cargo.toml`

Caused by:
  No such file or directory (os error 2)
error: `"cargo" "rustc" "-p" "alloc" "--release" "--manifest-path" "/var/folders/04/0ycqvr6d2rz8hn48t7y1w72r0000gn/T/xargo.sU3OCFevT8sa/Cargo.toml" "--target" "x86_64-blog_os.json" "--" "-Z" "force-unstable-if-unmarked"` failed with exit code: Some(101)
note: run with `RUST_BACKTRACE=1` for a backtrace
```

执行
```
rustc --version
```

输出
```
rustc 1.33.0-nightly (9eac38634 2018-12-31)
```

错误原因是 rustc 没有更新。于是使用 rustup 更新
```
rustup install nightly
```

然后切换默认工具链
```
rustup default nightly-x86_64-apple-darwin
```

输出
```
info: using existing install for 'nightly-x86_64-apple-darwin'
info: default toolchain set to 'nightly-x86_64-apple-darwin'

  nightly-x86_64-apple-darwin unchanged - rustc 1.34.0-nightly (350674b71 2019-02-28)
```

rustc 版本更新为
```
rustc 1.34.0-nightly (350674b71 2019-02-28)
```

这时再次执行
```
cargo xbuild --target x86_64-blog_os.json
```

得到正常输出
```
   Compiling array-init v0.0.4
   Compiling xmas-elf v0.6.2
   Compiling libc v0.2.49
   Compiling pulldown-cmark v0.0.3
   Compiling rand v0.4.6
   Compiling tempdir v0.3.7
   Compiling skeptic v0.5.0
   Compiling fixedvec v0.2.3
   Compiling x86_64 v0.3.6
   Compiling bootloader v0.3.14
   Compiling xy_os v0.1.0 (/Users/...)
    Finished dev [unoptimized + debuginfo] target(s) in 7.46s
```


### 如何使用预编译好的GCC交叉编译工具链

首先，在官网下载 [Prebuilt RISC‑V GCC Toolchain](https://www.sifive.com/boards) 并解压，拷贝解压所得文件夹的路径。

#### 临时设置

在命令行中输入 `export PATH=$PATH:[path]/bin` ， **[path]** 为刚刚拷贝的路径。这样便临时设置 shell 去指定目录寻找命令了。

#### 永久设置

如果需要比较懒，而且担心遗忘，可以在根目录的 **~/.bash_profile** 文件中添加：
```
export PATH=$PATH:[path]/bin
```

> 仅在 MacOS 中进行测试

### 如何查看 toolchain

首先使用 `rustup toolchain list` 查看所有已安装的 toolchain：
```
> rustup toolchain list
stable-x86_64-apple-darwin (default)
nightly-2019-01-01-x86_64-apple-darwin
nightly-x86_64-apple-darwin
```

有两种办法可以切换工具链，一种是全局的，一种是局部的：

**全局修改工具链**

`rustup default <toolchain>` 用于切换全局默认工具链。举例如下：
```
rustup default nightly-x86_64-apple-darwin
```

**局部修改工具链**

`rustup override set <toolchain>` 用于修改工作目录的工具链。举例如下：
```
// 修改工作目录的工具链
rustup override set nightly-x86_64-apple-darwin

// 取消工作目录的 override 设置
rustup override unset

// 查看已设置的默认工具链
rustup override list
```
