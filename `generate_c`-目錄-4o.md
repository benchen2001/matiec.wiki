`generate_c` 目錄是 matiec 編譯器的**C 程式碼產生階段（Stage 4）**的核心部分。它的主要目的是將經過語法分析、語意分析和型別檢查後的 IEC 61131-3 抽象語法樹（AST），**轉換成可編譯的 C 語言程式碼**。以下是對該目錄的完整深入探討與說明。

---

## 1. 目錄的角色與功能

`generate_c` 目錄的主要功能是：
- **將 IEC 61131-3 程式轉換為 C 程式碼**：包括結構化文本（ST）、指令列表（IL）、梯形圖（LD）、功能塊圖（FBD）和順序功能圖（SFC）。
- **處理變數存取與型別映射**：將 IEC 的變數（如 `VAR_INPUT`、`VAR_OUTPUT`、`VAR_GLOBAL` 等）映射到 C 的變數或存取機制。
- **處理功能塊（FB）與程式（PROGRAM）**：將功能塊和程式的執行邏輯轉換為 C 函式。
- **生成高效且可攜的 C 程式碼**：確保生成的程式碼能在多種目標平台上運行。

---

## 2. 目錄結構與檔案職責

### 主要檔案與功能

1. **`generate_c_base.cc/hh`**
   - **功能**：提供 C 程式碼產生器的基礎類別，包含通用的 AST 遍歷與輔助函式。
   - **內容**：
     - 處理基本型別（如 `INT`、`BOOL`）的 C 程式碼生成。
     - 管理輸出（如縮排、換行）。
     - 提供變數前綴處理的基礎功能。

2. **`generate_c_st.cc/hh`**
   - **功能**：專門處理結構化文本（Structured Text, ST）的 C 程式碼產生。
   - **內容**：
     - 遍歷 ST 的語句列表（如 `IF/THEN/ELSE`、`CASE`、`FOR`、`WHILE` 等）。
     - 處理運算式、函式呼叫、變數存取等。
     - 使用 `print_getter` 和 `print_setter` 來生成變數存取的 C 程式碼。

3. **`generate_c_il.cc/hh`**
   - **功能**：處理指令列表（Instruction List, IL）的 C 程式碼產生。
   - **內容**：
     - 將 IL 的指令（如 `LD`、`ST`、`ADD`、`SUB`）轉換為 C 程式碼。
     - 模擬 IL 的堆疊或累加器行為。

4. **`generate_c_ld.cc/hh`**
   - **功能**：處理梯形圖（Ladder Diagram, LD）的 C 程式碼產生。
   - **內容**：
     - 將接點、線圈、計時器、計數器等圖形元素轉換為 C 的邏輯判斷和函式呼叫。

5. **`generate_c_fbd.cc/hh`**
   - **功能**：處理功能塊圖（Function Block Diagram, FBD）的 C 程式碼產生。
   - **內容**：
     - 將功能塊實例與連線轉換為 C 的函式呼叫和變數賦值。

6. **`generate_c_sfc.cc/hh`**
   - **功能**：處理順序功能圖（Sequential Function Chart, SFC）的 C 程式碼產生。
   - **內容**：
     - 將 SFC 的步（Step）、轉移（Transition）、動作（Action）轉換為 C 的狀態機邏輯。

7. **`generate_c_typedecl.cc/hh`**
   - **功能**：處理型別宣告、資料結構、陣列、列舉等型別相關的 C 程式碼產生。
   - **內容**：
     - 生成型別的 C 定義（如結構體、陣列）。
     - 處理型別的初始化。

8. **`stage4out.cc/hh`**
   - **功能**：管理 C 程式碼的輸出。
   - **內容**：
     - 提供縮排、換行、檔案寫入等功能。
     - 確保生成的 C 程式碼格式清晰。

---

## 3. 核心類別與設計模式

### (1) Visitor Pattern（訪問者模式）

所有 `generate_c_*_c` 類別都繼承自基礎 visitor，針對 AST 的每一種節點型別（如變數、陣列、結構、運算式、語句等）實作對應的 `visit` 方法，產生對應的 C 程式碼。

### (2) 變數存取抽象

IEC 61131-3 變數有多種型態（本地、全域、外部、位址、FB 內部等），C 程式碼產生時會根據變數型態選擇不同的存取宏（如 `GET_VAR`, `GET_EXTERNAL`, `GET_LOCATED` 等，這些宏定義於 `accessor.h`），以隱藏底層細節。

### (3) 型別與作用域查找

產生器會利用 `absyntax_utils` 目錄下的工具（如 `search_var_instance_decl_c`、`search_fb_instance_decl_c` 等）查找變數、功能塊、型別的宣告與作用域，確保產生的 C 程式碼正確存取對應的資料。

---

## 4. 以 generate_c_st.cc 為例

### 類別 `generate_c_st_c`

#### 成員變數
- **`scope_`**：當前作用域，用於查找變數和功能塊。
- **`wanted_variablegeneration`**：控制變數生成模式（如 `expression_vg`、`complextype_base_vg`）。
- **`mode3_variation`**：控制功能塊陣列的存取模式（如 `mode3_set_fbarr`、`mode3_get_fbarr`）。

#### 關鍵方法
1. **`generate`**
   - 入口函式，接收語句列表並開始遍歷。
   - 呼叫 `statement_list_c::accept(*this)`，進一步遞迴處理每個語句。

2. **`print_getter`**
   - 根據變數型態（如本地、外部、位址）生成對應的 C 存取程式碼。
   - 使用 `GET_VAR`, `GET_EXTERNAL`, `GET_LOCATED` 等宏。

3. **`print_setter`**
   - 與 `print_getter` 類似，但用於生成變數賦值的 C 程式碼。

4. **`visit(symbolic_variable_c *symbol)`**
   - 處理符號變數的 C 程式碼生成。
   - 根據 `wanted_variablegeneration` 的值，決定如何生成變數存取程式碼。

5. **`visit(array_variable_c *symbol)`**
   - 處理陣列變數的 C 程式碼生成。
   - 支援多維陣列的存取。

6. **`visit(structured_variable_c *symbol)`**
   - 處理結構變數的 C 程式碼生成。
   - 支援結構體成員的存取。

---

## 5. 產生的 C 程式碼特點

- **可攜性高**：產生的 C 程式碼可用於多種平台，只要有對應的 runtime library。
- **結構清楚**：每個 POU（程式、功能塊、函式）對應一個 C 函式或結構體。
- **易於除錯**：產生的 C 程式碼保留了原始 IEC 程式的結構與語意，便於追蹤與維護。

---

## 6. 小結

`generate_c` 目錄是 matiec 編譯流程的最後一個主要轉換階段。它負責將高階、平台無關的 IEC 61131-3 AST 轉換成可移植的 C 程式碼。這個過程涉及複雜的語法映射、型別處理、變數存取抽象以及與運行時函式庫的配合。該目錄下的不同檔案分工合作，處理不同的 IEC 語言和通用功能，最終產生能夠被標準 C 編譯器處理的輸出。generate_c_st.cc 是其中處理結構化文本語言的關鍵實現。