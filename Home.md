## ALTRun 配置 (完善中...)

### 常规
![General](https://github.com/user-attachments/assets/842a5414-07ee-402d-af39-514fdb65745b)


文件管理器: 想要 ALTRun 搭配使用的资源管理器, 可带参数
> Windows 资源管理器 (默认): `Explorer.exe`
> 
> Total Commander: `C:\Apps\TotalCMD.exe /O /T /S`

Everything: 搜索工具 Everything 的路径, 可带参数
> 默认值: `C:\Apps\Everything.exe`


### 界面
![GUI](https://github.com/user-attachments/assets/43ff56d0-f457-4e7f-aa89-4c434db29ffd)


搜索结果数量
> 主窗口显示匹配到命令的数量, 可选 1~9

每列宽度
> 设定主界面命令展示区域每列的宽度, 用逗号分隔, 宽度值可以设置为
> * `数字` 宽度值, 单位是像素
> * `0` 隐藏此列
> * `Auto` 根据列的内容自动调整宽度
> * `AutoHdr` 根据列的内容和标题的文本来自动调整列宽, 推荐应用于最后一列, 它将被设置为至少和列表中剩余空间的宽度一样
>
> 推荐设置: `30,46,460,AutoHdr` `20,0,360,AutoHdr`

### 热键
<img width="552" height="535" alt="HOTKEY" src="https://github.com/user-attachments/assets/041d9934-983a-4802-a154-a5cc6d276a2e" />


### 索引
![Index](https://github.com/user-attachments/assets/4324da17-83ab-492d-9a80-24e07a7929a7)

索引位置
> 可以使用 绝对路径 或 AutoHotkey 以 A_ 开头的变量，以 `,` 分隔
> 
> 路径可包含空格，无需加引号
> 
> 默认值: `A_ProgramsCommon,A_StartMenu,C:\PortableApps`
> 
索引文件类型
> 索引文件类型，以 `,` 分隔
> 
> 默认值: `*.lnk,*.exe`
> 
索引目录深度
> 索引目录时搜索的深度, 选择过大深度可能会建立过多命令, 影响性能
> 
> `1` = 根目录
>
> `2` = 第一层子目录 (默认值)
> 
> `3` = 第二层子目录
> 
索引排除项
> 建立索引时排除的项目, 正则表达式, 以 `,` 分隔
> 
> 默认值: `Uninstall *`
> 

### Listary
![Listary](https://github.com/user-attachments/assets/39b1c43f-988b-43a0-a3a5-ff20b51e378d)

### 插件
![Plugins](https://github.com/user-attachments/assets/c5634b7f-b7d1-4107-9ea4-80af178459da)

### 状态统计
![Status](https://github.com/user-attachments/assets/72c71206-4d51-4833-bb25-5b7258f96afe)

### 关于
![About](https://github.com/user-attachments/assets/1871d59a-40a5-4bf2-809f-cd389cae69cb)