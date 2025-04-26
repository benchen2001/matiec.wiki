`generate_c` 目錄（generate_c）是 matiec 編譯器的**C 程式碼產生階段（Stage 4）**的核心。它的主要目的是將經過語法分析、語意分析、型別檢查後的 IEC 61131-3 抽象語法樹（AST），**轉換成可編譯的 C 語言程式碼**。這是將 PLC 程式最終落地到嵌入式平台或 PC 的關鍵步驟。

---

## 1. 目錄結構與檔案職責

### 主要檔案（常見命名，實際以專案為準）：

- **generate_c_base.cc/hh**  
  提供 C 程式碼產生器的基礎類別，包含 AST 遍歷、通用輔助函式、型別處理等。
- **generate_c_st.cc/hh**  
  專責**結構化文本（Structured Text, ST）**語言的 C 程式碼產生。處理 ST 的語句、表達式、流程控制、函式呼叫等。
- **generate_c_il.cc/hh**  
  處理**指令列表（Instruction List, IL）**語言的 C 程式碼產生。
- **generate_c_ld.cc/hh**  
  處理**梯形圖（Ladder Diagram, LD）**語言的 C 程式碼產生。
- **generate_c_fbd.cc/hh**  
  處理**功能塊圖（Function Block Diagram, FBD）**語言的 C 程式碼產生。
- **generate_c_sfc.cc/hh**  
  處理**順序功能圖（Sequential Function Chart, SFC）**語言的 C 程式碼產生。
- **generate_c_typedecl.cc/hh**  
  處理型別宣告、資料結構、陣列、列舉等型別相關的 C 程式碼產生。
- **stage4out.cc/hh**  
  管理 C 程式碼的輸出（如縮排、換行、檔案寫入等）。

---

## 2. 主要類別與設計模式

### (1) Visitor Pattern（訪問者模式）

所有 `generate_c_*_c` 類別都繼承自基礎 visitor，針對 AST 的每一種節點型別（如變數、陣列、結構、運算式、語句等）實作對應的 `visit` 方法，產生對應的 C 程式碼。

### (2) 變數存取抽象

IEC 61131-3 變數有多種型態（本地、全域、外部、位址、FB 內部等），C 程式碼產生時會根據變數型態選擇不同的存取宏（如 `GET_VAR`, `GET_EXTERNAL`, `GET_LOCATED` 等，這些宏定義於 `accessor.h`），以隱藏底層細節。

### (3) 型別與作用域查找

產生器會利用 `absyntax_utils` 目錄下的工具（如 `search_var_instance_decl_c`、`search_fb_instance_decl_c` 等）查找變數、功能塊、型別的宣告與作用域，確保產生的 C 程式碼正確存取對應的資料。

---

## 3. 重要功能與挑戰

### (1) 語言特性映射

- **流程控制**：如 `IF/THEN/ELSE`、`CASE`、`FOR`、`WHILE`、`REPEAT` 轉換為 C 的對應語法。
- **運算式**：將 IEC 運算式（含型別自動轉換、布林/位元/字串/時間等）轉換為 C 運算式或呼叫對應的 C 函式。
- **功能塊（FB）**：每個 FB 實例對應一個 C 結構體，FB 執行對應一個 C 函式，並正確處理 EN/ENO、狀態、輸入/輸出/內部變數。
- **特殊型別**：如 `TIME`、`DATE`、`STRING` 等，會對應到 C 的結構體或特殊處理。

### (2) 變數存取與參考

- **本地變數**：直接存取。
- **外部變數**：透過 `GET_EXTERNAL` 等宏存取，可能涉及硬體或外部 API。
- **位址變數（AT %）**：透過 `GET_LOCATED` 等宏存取。
- **FB 內部變數**：透過結構體成員存取。
- **指標/參考**：正確處理 C 的 `*`、`&`、`->` 等語法。

### (3) 產生器狀態管理

- 產生器會根據目前處理的 AST 節點，切換不同的「變數產生模式」（如 `expression_vg`, `complextype_base_vg`, `complextype_suffix_vg`），以正確產生複雜變數（如結構、陣列、指標）的 C 程式碼。

---

## 4. 以 generate_c_st.cc 為例

- **建構子**：初始化各種查找工具與作用域。
- **generate**：入口函式，對語句列表進行遍歷與程式碼產生。
- **print_getter/print_setter**：根據變數型態與存取模式，產生正確的 C 存取程式碼。
- **visit(symbolic_variable_c*)/visit(array_variable_c*)/visit(structured_variable_c*)**：根據 AST 節點型別，產生對應的 C 程式碼。
- **visit(deref_operator_c*)/visit(ref_expression_c*)**：處理指標與參考的 C 語法轉換。
- **visit(add_expression_c*)/visit(and_expression_c*)**：處理各種運算式的 C 語法轉換，必要時呼叫 C 標準函式或 matiec runtime 函式。

---

## 5. 產生的 C 程式碼特點

- **可攜性高**：產生的 C 程式碼可用於多種平台，只要有對應的 runtime library。
- **結構清楚**：每個 POU（程式、功能塊、函式）對應一個 C 函式或結構體。
- **易於除錯**：產生的 C 程式碼保留了原始 IEC 程式的結構與語意，便於追蹤與維護。

---

## 6. 小結

`generate_c` 目錄是 matiec 將 IEC 61131-3 程式最終落地為 C 程式碼的關鍵。它結合了 AST 遍歷、型別與作用域查找、變數存取抽象、語言特性映射等多種技術，確保產生的 C 程式碼既正確又高效，能夠在各種目標平台上運行。這是 matiec 編譯器最具工程價值的模組之一。