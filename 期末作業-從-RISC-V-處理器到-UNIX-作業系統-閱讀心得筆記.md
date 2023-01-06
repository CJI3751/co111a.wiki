# 筆記
## RISC-V處理器簡介
RISC-V是一個基於精簡指令集(RISC)原則的開源指令集架構（ISA），由加州大學柏克萊分校的 Krste Asanović 教授在 2010年開始的一個專案，後來《計算機結構教科書的著名作者 David Patterson 也加入了此一計畫。

RISC-V 指令集除了精簡之外，還能具有良好的效能，採用開放原始碼的方式，讓任何人自由地設計、製造和銷售RISC-V晶片和軟體而不必支付給任何公司專利費。
## RISC-V 處理器的架構
RISC-V 處理器內含 32 個整數暫存器 (x0-x31)，若掛上浮點運算單元，則會再多出 32 個浮點暫存器 (f0-f31)，這些暫存器都有自己的別名(ABI Name)如下圖:
![image](https://user-images.githubusercontent.com/99936049/210948571-6e8938c6-bef1-41ad-a8a7-27ee505ddb0a.png)

還有一個重要的暫存器就是 PC (Program Counter) ， RISC-V 的 PC 不屬於 x0-x31 ，而是一個獨立的暫存器，一般指令無法存取，想要讀取 PC 得用 auipc 這樣的特殊指令。

除了這些基本暫存器之外，RISC-V 還定義一群控制暫存器 CSR (Control Status Registers)，CSR 暫存器在設計作業系統時會很有用，例如我們可以透過讀取 time 得到目前的時間值
## RISC-V 指令集
商用的處理器通常定義了很多指令，處理器的設計公司 (像是 Intel, ARM) 會根據需要持續的擴充指令集。

RISC-V 的指令集可區分為很多群，最基礎的是 RV32I 整數指令集，若要納入整數乘除法，可加入 RV32M 指令集。因此若我們用 RV32IM 代表 32 位元含乘除法的指令集 (RV32IM = RV32I + RV32M)，以下是較常見的 RISC-V 指令集。

RV32I：基础整数指令集 (固定不變)，是必備的指令集
RV32M：乘法和除法
RV32F：單精度浮点操作（和 RV32D:雙精度浮點操作）
RV32A：原子操作
RV32C：可选的压缩扩展 (對應 32 位元的 RV32G)
RV32B：基本擴展。
RV32V：向量扩展（SIMD）指令
RV64G：RISC-V 的 64 位地址版本。
## RISC V 的中斷與異常處理
RISC-V 架構定義了許多暫存器，部分暫存器被定義為控制和狀態暫存器，也就是CSR (Control and status registers) ，用於配置或是紀錄處理器的運作狀況。
* CSR

　mtvec 當進入異常時， PC (Program counter) 會進入 mtvec 所指向的地址並繼續運行。

　mcause 紀載異常的原因

　mtval 紀載異常訊息

　mepc 進入異常前 PC 所指向的地址。若異常處理完畢， Program counter 可以讀取該位址並繼續執行。

　mstatus 進入異常時，硬體會更新 mstatus 寄存器的某些域值。

　mie 決定中斷是否被處理。

　mip 反映不同類型中斷的等待狀態。

* Memory Address Mapped

　mtime 紀錄計時器的值。

　mtimecmp 儲存計時器的比較值。

　msip 產生或結束軟體中斷。

　PLIC(Platform-Level Interrupt Controller) 

## 異常
處理器是藉由接收指令進行運作的，若處理器在執行指令流的時候遇到無法預期的情況，便稱之為異常。(異常與中斷非常相似，最主要的差別是異常發生於硬體、程序上的故障。)

## 異常的類型

異常主要分成兩大類型:

* 同步異常

要判斷異常屬於同步或是異步最簡單的方式是: 在同樣的程序以及環境執行 n 次都能將同樣的異常狀態重現，該異常就可以被歸類到同步異常。常見狀況有:

非法指令產生的錯誤

在 Debugger 設置斷點

擷取指令時訪問到非法的地址空間

訪問地址的屬性出現錯誤

存取指令地址時產生的非對齊錯誤

* 異步異常

異步異常又能在被細分為兩種狀態: 精確的異步異常以及不精確的異步異常:

異常 | 描述
-- | --
精確的異步異常 | 外部中斷
不精確的異步異常 | 讀寫內存時出錯
## 異常處理
### Trap

當異常發生時，處理器會停止手邊的工作，再將 Program counter 的位址指向 mtvec 所指的位址並開始執行。這樣的行為就好像是主動跳入陷阱一樣，因此，在 RISC-V 的架構中將這個動作定義為 Trap。

### 更新 CSR Register (mcause)

在 RISC-V 架構中有定義: 當進入異常時硬體會更新 mcause register 的值，開發者可以透過軟體去讀取 mcause 以分析造成異常的具體原因。

### 更新 CSR Register (mepc)

mepc Register 被用來存放跳入 Trap 前 PC 指向的指令位址，待異常處理結束後， PC 會將 mepc 存放的指令位址讀入並開始執行。

### 更新 CSR Register (mtval)
mtval register 又稱為 mbadaddr register ，在 RISC-V 的規格書有定義:

當進入異常時，硬體會自動更新 mtval register 的值，以紀錄造成異常發生的暫存器訪問地址或是指令編碼。

從上面的敘述就可以知道， mtval 會有兩種寫入的 Case ，分別是:

暫存器訪問造成的異常 包括如硬件斷點、存取指令、儲存器讀寫時造成的異常。這時，硬體會將儲存器訪問的地址記錄到 mtval 當中。

非法指令造成的異常

除了 RVC 指令集外，其他合法 RISC-V 指令集的 OPCODE 末兩碼都是 11。

在這個情況中，硬體會將非法的指令編碼記錄到 mtval 當中。

### 更新 CSR Register (mstatus)
mstatus 紀載了大量的資料，根據 RISC-V 架構的規定: 當進入異常時，硬體會自動更新 mstatus 的某些域值。

### 退出異常狀態
當異常處理程序完成後，需要從異常服務退出。在 RISC-V 架構中定義了一組用於退出異常的指令 (Trap-Return Instruction) ，包括:

MRET

SRET

URET

分別對應了 Machine Mode, Supervisor Mode 以及 User Mode。 使用 MRET 指令退出異常後，硬體會做兩件事情:

從 mepc 指向的指令位址開始執行

更新 mstatus register

## 中斷
現今的作業系統都具備多工處理的能力，不管你的電腦是單核心、雙核心甚至是以上，處理器都必須設計有中斷的能力，讓作業系統能指派不同的程式給處理器運行，達成所謂的多工。
在 RISC-V ISA 的定義中，中斷主要分成以下四種，分別是:

### External Interrupt
External Interrupt 是指源自處理器外部造成的中斷，像是 UART、GPIO 等外部設備產生的中斷。
通常，因為有多個外部設備，在處理器外面會有一個控制器先將外部的中斷請求做預處理，等到處理完成後，若處理器沒有關閉 Interrupt 的功能，處理器才會真正執行中斷。

### Timer Interrupt

RISC-V 架構有規定，系統平台必須要有一個計時器。並且，該計時器必須具備兩個 64-bit 的暫存器 mtime 以及 mtimecmp，前者用於紀錄當前計數器的值，後者則是 mtime 的比較值，

當 value of mtime > value of mtimecmp 時便會產生中斷。

### Software Interrupt

軟體中斷是否被系統受理由 MIE Register 的 MSIE 域控制（1 為 Enable，0 為 Disable）。

若硬體執行緒將 MSIP 寫入 1 會觸發 Machine Mode 的軟體中斷，當中斷處理完畢後，必須再將 MSIP 歸 0

### Dubug Interrupt

該中斷用於 Debugger 的實作。

## 中斷屏蔽

異常不能被屏蔽，但是中斷可以。

RISC-V 定義了 MIE Register，讓它可以控制中斷的屏蔽。
![image](https://user-images.githubusercontent.com/99936049/210951513-9096ff39-820f-4377-8aa5-e8c0facca7b4.png)

## 中斷等待
RISC-V 定義了 MIP Register ，可以用來查詢中斷的等待狀態。
![image](https://user-images.githubusercontent.com/99936049/210953658-28413eea-7ee9-4912-baa9-8a3b028b4341.png)

# C語言的設計理念與技術特徵
速度快(優點：快，缺點：錯誤處理很差)

沒有垃圾蒐集機制 (Garbage Collection)(指一種自動的記憶體管理機制。當某個程式占用的一部分記憶體空間不再被這個程式存取時，這個程式會藉助垃圾回收演算法向作業系統歸還這部分記憶體空間。垃圾回收器可以減輕程式員的負擔，也減少程式中的錯誤。)(優點：快，缺點：麻煩又容易出錯)

有指標 (用來儲存記憶體位址)，可透過指標存取任何記憶體。(優點：低階存取，缺點：指標會亂指(指標亂指原因:指標變數在宣告時沒有設定一個初始值，也就是沒有把指標變數先透過類似「int　*pointer_a = &a ; 」的語法先指派一個初始值給它，則這時候指標就會「亂指」))

編譯式 (非解譯式) (優點：執行快，缺點：需要花時間編譯)

## 使用GDB為系統程式除錯
GNU Debugger ， 簡稱 GDB ，是 GNU 軟體系統中的除錯器，由於其具有可移植的優點，在現今的主流處理器架構與作業系統平台上都可以看見 GDB 的身影。

使用 GDB 進行除錯

如果要使用 GDB 對 C 程式進行除錯，需要在編譯時添加 -g 參數:

$ gcc main.c -g -o main

等到 gcc 編譯完成後，我們便可以使用 gdb 打開可執行檔案進行除錯:

gdb ./main

使用 -g 產生除錯訊息會大大的增加應用程式的檔案大小，一般在發佈應用程式時是不會以 -g 參數編譯的。 除錯完成後，我們可以使用 strip 指令清掉應用程式中的除錯資訊:

strip main
### 常見指令
gdb 的常見指令如下:

help h: 顯示指令簡短說明，如: help breakpoint 。

file: 開啟檔案，等同於 gdb filename 。

run r: 繼續或是重新執行程式。

kill: 中止執行中的程式。

backtrace bt: 追蹤 Stack ，會顯示出上層所有 frame 的簡略資訊。

print p: 印出變數內容。

list l: 印出程式碼。

whatis：印出變數的型態。例： whatis i，印出變數 i 的型態。

breakpoint b, bre, break: 設定中斷點

使用 info breakpoint 或是 info b 查看已設定了哪些中斷點。
在程式被中斷後，使用 info line 來查看正停在哪一行。
continue c, cont: 由目前中斷的地方開始繼續執行。

frame: 顯示正在執行的行數、副程式名稱、及其所傳送的參數等等 frame 資訊。 　frame 2: 看到 #2，也就是上上一層的 frame 的資訊。

next n: 單步執行，但遇到 frame 時不會進入 frame 中單步執行。

step s: 單步執行。但遇到 frame 時則會進入 frame 中單步執行。

until: 直接跑完一個 while 迴圈。

return: 中止執行該 frame（視同該 frame 已執行完畢）， 　並返回上個 frame 的呼叫點。功用類似 C 裡的 return 指令。

finish: 執行完這個 frame。當進入一個過深的 frame 時，如：C 函式庫， 　可能必須下達多個 finish 才能回到原來的進入點。

up: 直接回到上一層的 frame，並顯示其 stack 資訊，如進入點及傳入的參數等。

up 2: 直接回到上三層的 frame，並顯示其 stack 資訊。

down: 直接跳到下一層的 frame，並顯示其 stack 資訊。

必須使用 up 回到上層的 frame 後，才能用 down 回到該層來。

display: 在遇到中斷點時，自動顯示特定變數的內容。

undisplay: 取消 display 。

commands: 在遇到中斷點時要自動執行的指令。

info: 顯示一些特定的資訊，如：

info break 顯示中斷點，
info share 顯示共享函式庫資訊。
disable: 暫時關閉某個 breakpoint 或 display 。

enable: 將被暫時關閉的功能啟用。

clear/delete: 刪除某個 breakpoint 。

set: 設定特定參數，如: set env 設定/修改環境變數。

unset: 取消特定參數，如: unset env 刪除環境變數。

show: 顯示特定參數。如: show environment 顯示環境變數。

attach PID: 載入已執行中的程式以進行除錯。其中的 PID 可由 ps 指令取得。

detach PID: 釋放 attached program。

shell: 執行 Shell 指令，例如: shell ls 會呼叫 shell 並執行 ls 指令。

quit: 離開 gdb 。

Enter: 直接執行上個指令。

# 心得
這次選讀了從 RISC-V 處理器到 UNIX 作業系統，裡面的內容有未曾接觸過的領域，剛開始讀的時候，有許多部分的專業知識都還需要再上網找資料，去加深自己的理解，從中也學到了許多，也對先前就學過的知識有更深一步的了解。RISC-V的處理器架構，我在讀之前是完全沒有聽說過的，只知道有x86和Arm這些處理器架構，而現在讀完有關RISC-V的內容後。也得知了目前處理器架構市場封閉的情況，由於INTEL和ARM的壟斷(需要一大筆的授權費用)導致設計主流CPU十分的困難，開發一個CPU需要多種專業的設計知識，包括電子邏輯、編譯器和作業系統。這種資源在專業工程團隊之外很難見到。所以現代且高品質的通用電腦指令集近年來除了學術環境以外並沒有在任何地方被廣泛使用。而RISC-V允許任何人設計、製造和銷售RISC-V晶片而不需支付費用，減少研發的成本，非常適合普通人利用RISC-V，自行實現一個CPU，並加以應用。
而由於內容很多，需要補足的知識量很多，許多部份還是一知半解，現在還在摸索，目前只理解了RISC-V的機構和指令集。
# 參考文獻
https://hackmd.io/@NewbornforE123/HJ0leXXgU

https://ithelp.ithome.com.tw/articles/10269479

https://zh.wikipedia.org/wiki/RISC-V
