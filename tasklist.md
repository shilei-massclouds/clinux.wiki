### ArceOS方面

1. 把基于feature的静态编译，改为基于环境变量的动态分支。（易）

   例：如下基于feature的动态形式

   ```rust
       #[cfg(any(feature = "fs", feature = "net", feature = "display"))]
       {
           #[allow(unused_variables)]
           let all_devices = axdriver::init_drivers();
   
           #[cfg(feature = "net")]
           axnet::init_network(all_devices.net);
   
           #[cfg(feature = "display")]
           axdisplay::init_display(all_devices.display);
       }
   ```

   改为基于环境变量的动态分支：

   ```rust
       if has_feature("fs") || has_feature("net") || has_feature("display") {
           #[allow(unused_variables)]
           let all_devices = axdriver::init_drivers();
   
           if has_feature("net") {
               axnet::init_network(all_devices.net);
           }
   
           if has_feature("display") {
           	axdisplay::init_display(all_devices.display);    
           }
       }
   ```

   可以先clone ArceOS，尝试实现上述机制。然后尝试基于宏，让ArceOS兼容支持两种模式。

2. 让ArceOS支持动态的组件加载和OS组装方式。（难）

   参照cLinux的方式，把axhal最后要调用的axruntime::rust_main替换为等价于cLinux中startup::load_modules的函数，然后逐步让ArceOS支持动态加载组件构造OS的机制。

3. 自动提取ArceOS组件并转化为cLinux组件的方式。（中）

### UniKernel方面

1. cLinux支持内核态Linux API和应用。（难）
2. cLinux支持内核态运行sqlite/redis等Linux应用。（难）

### 宏内核方面

1. cLinux支持用户态Linux syscall和应用。（难）
2. cLinux支持用户态运行sqlite/redis等Linux应用。（难）
3. 获取cLinux和原生Linux运行sqlite/redis等典型应用的性能对比报告。（易）