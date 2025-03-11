## Welcome to the ALTRun Wiki!

## ALTRun 配置
### 常规
### 索引
### 界面
![GUI](https://github.com/user-attachments/assets/d445410c-752b-4101-bcb6-891fb75b55f7)
* 搜索结果数量
* 每列宽度 - 设定主界面命令展示区域每列的宽度,单位是像素,用逗号分隔 (例如: 第一列宽度,第二列宽度,第三列宽度,第四列宽度), 宽度值设置为0时为隐藏此列.除了设置为数字之外,也可以设置为 Auto (根据列的内容自动调整宽度), AutoHdr (根据列的内容和标题的文本来自动调整列宽,以其中较宽的为准. 推荐应用于最后一列, 它将被设置为至少和列表中剩余空间的宽度一样.)


### 热键
### Listary
### 插件
### 状态统计
### 关于
### 配置文件说明 (.ini)
* EnableSendTo: "Whether to create a 'send to' menu"
* InStartMenu: "Whether to add a shortcut to the start menu"
* IndexDir: "Index location, use full path or AHK variable starting with A_, must be separated by '|', the path can contain spaces, without quotation marks"
* IndexType: "The index file types must be separated by '|'"
* IndexExclude: "excluded files, the regular expression"
* IndexFullPath: "Search full path of the file or command, otherwise only search file name"
* KeepInput: "Do not clear the content of the edit box when the window is hidden"
* TCPath: "Total Commander path with parameters, eg: C:\Apps\TotalCMD64\Totalcmd64.exe /O /T /S, use explorer instead if set to empty"
* SelectTCPath: "Select Total Commander file path"
* HideOnLostFocus: "The window closes after the window lost focus"
* EscClearInput: "When press Esc, if there is content in the input box, it will be cleared, and if there is no content, the window will be closed"
* Editor: "The editor used to open the configuration file, the default is the editor associated with the resource manager"
* SendToGetLnk: "If the file sent using the Send To menu is a .lnk shortcut, add the target file after reading the path from the file"
* EverythinTT: "Everything.exe file path"
* ListRows: "The number of rows displayed in the list, if more than 9 rows, the shortcut key to locate this row will be invalid."
* Col2Width: "Width of the second column, that is, display a column of file and function. Set 0 to hide 2nd column"
* ListGrid: "Show Grid in command ListView"
* FontName: "Font Name, eg. Default, Segoe UI, Microsoft Yahei"
* FontSize: "Font Size, Default is 10"
* FontColor: "Font Color, eg. cRed, cFFFFAA, cDefault"
* CtrlColor: "Set Color for Controls in Window"
* WinColor: "Window background color, including border color, current command detail box color, value can be like: White, Default, EBFFEB, 0xEBFFEB"
* Background: "Background picture, the background picture can only be displayed in the border part. Set to 'Default' to use default background."
* Hotkey1: "Shortcut key 1`nThe priority is higher than the default Alt + series keys, do not modify the Alt mapping unless necessary"
* Trigger1: "Function to be triggered by Hotkey 1"
* Hotkey2: "Shortcut key 2`nThe priority is higher than the default Alt + series keys, do not modify the Alt mapping unless necessary"
* Trigger2: "Function to be triggered by Hotkey 2"
* Hotkey3: "Shortcut key 3`nThe priority is higher than the default Alt + series keys, do not modify the Alt mapping unless necessary"
* Trigger3: "Function to be triggered by Hotkey 3"
* GlobalHotkey1 : "Global hotkey 1 to activate ALTRun"
* GlobalHotkey2 : "Global hotkey 2 to activate ALTRun"
* AutoSwitchDir: "Listary - Auto Switch Dir"
* FileManager: "Win Title or Class name of the File Manager, separated by '|', default is: ahk_class CabinetWClass|ahk_class TTOTAL_CMD"
* DialogWin: "Win Title or Class name of the Dialog Box which Listary Switch Dir will take effect, separated by '|', default is: ahk_class #32770"
* ExcludeWin: "Exclude those windows that do not want Listary Switch Dir to take effect, separated by '|', default is: ahk_class SysListView32|ahk_exe Explorer.exe"