## RISC-V處理器簡介
RISC-V 開放指令集處理器是加州大學柏克萊分校的 Krste Asanović 教授在 2010年開始的一個專案，後來《計算機結構教科書的著名作者 David Patterson 也加入了此一計畫。

RISC-V 指令集除了精簡之外，還能具有良好的效能，加上採用開放原始碼的方式，逐漸在 x86, ARM 等強勢處理器的世界裡，打開了一條道路。

可以從以下官方網站取得很多 RISC-V 相關技術資訊，包含開發工具鏈與技術手冊等等。
* RISC-V 官網 -- https://riscv.org/
* 軟體 -- https://riscv.org/exchange/software/
* 開發板 -- https://riscv.org/exchange/
* 處理器原始碼 -- https://riscv.org/exchange/cores-socs/
* 技術手冊 -- https://riscv.org/technical/specifications/

## RISC-V 處理器的架構
RISC-V 處理器內含 32 個整數暫存器 (x0-x31)，若掛上浮點運算單元，則會再多出 32 個浮點暫存器 (f0-f31)。

這些暫存器有個比較好記的別名 (ABI Name)，例如 x0 的別名為 Zero，因為該暫存器為唯讀，而且數值永遠都是 0。 x1 又稱 ra (return address) ，因為用來儲存返回位址。x2 又稱 sp (stack pointer) ，是堆疊暫存器。

有些暫存器的別名是一整群的，例如 t1-t6 (temporaries) 都是臨時變數暫存器。 a0-a7 為參數暫存器 (arguments)，s0-s11 則是 Saved Registers。

還有一個重要的暫存器就是 PC (Program Counter) ， RISC-V 的 PC 不屬於 x0-x31 ，而是一個獨立的暫存器，一般指令無法存取，想要讀取 PC 得用 auipc 這樣的特殊指令。

除了這些基本暫存器之外，RISC-V 還定義一群控制暫存器 CSR (Control Status Registers)，CSR 暫存器在設計作業系統時會很有用，例如我們可以透過讀取 time 得到目前的時間值。

## RISC-V 指令集
商用的處理器通常定義了很多指令，處理器的設計公司 (像是 Intel, ARM) 會根據需要持續的擴充指令集。

RISC-V 的指令集可區分為很多群，最基礎的是 RV32I 整數指令集，若要納入整數乘除法，可加入 RV32M 指令集。因此若我們用 RV32IM 代表 32 位元含乘除法的指令集 (RV32IM = RV32I + RV32M)，以下是較常見的 RISC-V 指令集。

* RV32I：基础整数指令集 (固定不變)，是必備的指令集
* RV32M：乘法和除法
* RV32F：單精度浮点操作（和 RV32D:雙精度浮點操作）
* RV32A：原子操作
* RV32C：可选的压缩扩展 (對應 32 位元的 RV32G)
* RV32B：基本擴展。
* RV32V：向量扩展（SIMD）指令
* RV64G：RISC-V 的 64 位地址版本。

## RISC-V 指令格式
RISC-V 的指令格式共有六種，如下圖所示：
![image](https://user-images.githubusercontent.com/99936049/210507098-e3b3a61f-3383-4829-bf0b-81f46278f531.png)



(參考和複製老師的[RISC-V](https://github.com/riscv2os/riscv2os/wiki/riscvOverview) 處理器 的內容)