

# HRKeyboardAnimation
傻瓜式防键盘遮挡输入

CocoaPod:
```
pod 'HRKeyboardAnimation', '~> 0.0.1'
```


###只需要三步就可以完成操作

#####添加观察者

需要先引入头文件：`UIView+KeyboardAnimation.h`

```
- (void)viewDidLoad {
    [super viewDidLoad];
    [self.view addKeyboardNotification];
}
```

#####隐藏键盘操作

```
[[self.view getIsEditingText] resignFirstResponder];
```

#####移除观察者

```
- (void)dealloc {
    [self.view removeKeyboardNotification];
}
```

[--> 博客 <--](http://www.jianshu.com/p/179b74168b93)
