# GRUB Theme - CyanKylin

关于我自己OC“青麒”的GRUB主题。

## 预览

以下为`1920x1080`画面的预览图。若使用其它分辨率，关键UI位置和大小可能有所不同。

![Preview](preview-1080p.jpg)

该主题在`1920x1080`分辨率下效果最佳。在其它`16:9`分辨率下，字体的大小会有所改变；对于其他比例，该主题会尽可能显示左侧画面。

该主题最大支持`32:9`的分辨率比例。

## 使用方法

### 直接安装

待补

### NixOS

#### 常规方式

仓库的`src`目录本身就是个完整主题。因此，只需要在下载仓库后指定文件夹即可：

```nix
{ ... }:

let
  grubThemeRepo = builtins.fetchGit {
    url = "https://github.com/FZQ0003/grub-theme-cyankylin.git";
    ref = "master";
    rev = "d5d2198a020a37f92c15e284c933250c3678ec79";
  };
in {
  imports = [ ];

  boot.loader.grub.enable = true;
  boot.loader.grub.theme = "${grubThemeRepo}/src";
  # Add other grub config here...
}
```

#### Flakes

我还没写`flake.nix`，待补

### Ventoy

以下操作均在`Windows`操作系统进行。在其它系统，思路也是一致的。

1. 将`src`目录复制到`Ventoy`驱动器下任意位置，并重命名。这里假设为`V:\themes\cyankylin`。
2. 编辑`V:\ventoy\ventoy.json`文件，修改`theme`字段下`file`和`fonts`字段。`file`字段决定了主题，`fonts`字段决定主题内自定义字体是否正常显示。
3. 享受主题。

```json
{
    "control": ...,
    "theme": {
        "file": "/themes/cyankylin/theme-ventoy.txt",
        "gfxmode": "max",
        "fonts": [
            "/themes/cyankylin/fusion-pixel-12px-monospaced-24.pf2"
        ]
    },
    "injection": ...
}
```

> 推荐使用`VentoyPlugson.exe`工具修改配置，不容易出错。

## 借物表

* [Fusion Pixel 12px M](https://github.com/TakWolf/fusion-pixel-font): 与GRUB配合极佳的像素字体。这里将12px扩展为24px。
* [Ventoy Themes](https://github.com/odiegoduarte/ventoy-themes): 使用了终端UI素材，参考了边框类UI设计方法。
* [GRUB2 Themes](https://github.com/vinceliuice/grub2-themes): 参考了`theme.txt`写法。
