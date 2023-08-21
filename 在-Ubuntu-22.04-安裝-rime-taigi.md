# 作業摘要

rime-taigi 輸入法運作的基礎，為：中州韻（RIME）輸入法平台。

**作業環境**：

- 作業系統： Ubuntu 22.04
- 桌面環境： Gnome
- 輸入平台： IBus

**作業程序**

1. 安裝中州韻（RIME）作業平台；
2. 安裝東風破輸入法管理工具；
3. 安裝 rime-taigi 台語輸入法。

# 安裝中州韻（RIME）作業平台

```
sudo apt install ibus-rime
```

# 安裝東風破輸入法管理工具

「東風破（plum）」為 RIME 平台專用的「輸入法安裝工具」。

官網網址： https://github.com/rime/plum

（1）安裝東風破（plum）軟件

```
$ cd ~/.config/ibus/rime
$ curl -fsSL https://git.io/rime-install | bash
```

（2）設定「東風破」執行環境

1. 設定 rime-install 執行檔，存在於目錄： /usr/local/bin/ 路徑中。

    $ sudo ln -nfs ~/.config/ibus/rime/plum/rime-install /usr/local/bin

2. 設定 rime_dir 環境變數：指定 Rime 安裝目錄存在處。

    vim ~/.bashrc

3. 在指令介面（Command Shell）設定檔 **.bashrc** ，加入如下之設定：

    ...
    export rime_dir="$HOME/.config/ibus/rime"


4. 重啟指令介面（Command Shell）：

    $ source ~/.bashrc



# 安裝 rime-taigi 台語輸入法

（1）啟用 RIME 使用者層級設定

IBus 輸入法平台運作時，ibus-rime 設定檔的預設目錄路徑為：
/usr/share/rime-data/default.yaml 。為避免更動作業系統層級的預設，
最好將之改為使用者層級的個人化設定： ~/.config/ibus/rime/default.yaml 。

```
cd ~/.config/ibus/rime
cp /usr/share/rime-data/default.yaml .
```

（2）使用東風破安裝 rime-taigi 輸入法

```
bash rime-instll AlanJui/rime-taigi 
```

（3）設定 RIME 設定檔

```
vim default.yaml
```

加入以下設定：

```
...
schema_list:
  - schema: taigi
  ...
```

（4）要求 RIME 輸入平台重新部署

執行 RIME 輸入法中的「佈署」指令。