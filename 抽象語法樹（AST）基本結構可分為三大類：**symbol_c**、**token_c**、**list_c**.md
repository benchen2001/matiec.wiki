根據你提供的 absyntax.hh 及 absyntax.def，matiec 編譯器在 `stage1_2` 階段的抽象語法樹（AST）基本結構可分為三大類：**symbol_c**、**token_c**、**list_c**，以及由巨集（如 SYM_TOKEN、SYM_REFx、SYM_LIST）展開的各種語法節點類別。以下為完整深入說明：

---

## 1. AST 基本類別

### (1) symbol_c
- **說明**：所有 AST 節點的基底類別。
- **功能**：
  - 提供位置資訊（行、列、檔名、順序等）。
  - 提供型別分析、常數摺疊、作用域等註記欄位。
  - 支援 visitor 模式（accept 方法）。
- **用途**：所有語法節點都繼承自 symbol_c。

### (2) token_c
- **說明**：代表詞法單元（token）的葉節點，繼承自 symbol_c。
- **功能**：
  - 增加 value 欄位，儲存實際字串值（如識別字、常數等）。
- **用途**：如 `identifier_c`、`integer_c`、`real_c`、`single_byte_character_string_c` 等。

### (3) list_c
- **說明**：代表節點列表的容器節點，繼承自 symbol_c。
- **功能**：
  - 管理一組 symbol_c* 元素（如變數清單、語句清單）。
  - 提供元素插入、查找、刪除等操作。
- **用途**：如 `var_declaration_list_c`、`statement_list_c`、`input_declaration_list_c` 等。

---

## 2. AST 節點巨集展開

### (1) SYM_TOKEN
- **語法**：`SYM_TOKEN(class_name_c, ...)`
- **說明**：產生繼承自 token_c 的類別，代表單一詞法單元。
- **範例**：`SYM_TOKEN(identifier_c)`、`SYM_TOKEN(integer_c)`、`SYM_TOKEN(real_c)`

### (2) SYM_REF0 ~ SYM_REF6
- **語法**：`SYM_REFx(class_name_c, ref1, ref2, ..., ...)`
- **說明**：產生繼承自 symbol_c 的類別，代表有 x 個子節點的語法結構。
- **範例**：
  - `SYM_REF1(neg_real_c, exp)`：一元運算節點
  - `SYM_REF2(add_expression_c, l_exp, r_exp)`：二元運算節點
  - `SYM_REF3(function_declaration_c, name, type, body)`：三子節點結構

### (3) SYM_LIST
- **語法**：`SYM_LIST(class_name_c, ...)`
- **說明**：產生繼承自 list_c 的類別，代表一組同類型節點的清單。
- **範例**：`SYM_LIST(var_declaration_list_c)`、`SYM_LIST(statement_list_c)`

---

## 3. AST 節點分類與說明

### (A) 基本語彙節點
- `identifier_c`：識別字
- `integer_c`、`real_c`、`boolean_true_c`、`boolean_false_c`：常數
- `single_byte_character_string_c`、`double_byte_character_string_c`：字串常數

### (B) 型別節點
- `int_type_name_c`、`bool_type_name_c`、`real_type_name_c` 等：基本型別
- `simple_type_declaration_c`、`array_type_declaration_c`、`structure_type_declaration_c`：型別宣告
- `subrange_type_declaration_c`、`enumerated_type_declaration_c`：子範圍、列舉型別

### (C) 變數與宣告節點
- `symbolic_variable_c`、`array_variable_c`、`structured_variable_c`：變數存取
- `var_declarations_c`、`input_declarations_c`、`output_declarations_c`：變數宣告區塊
- `var1_init_decl_c`、`array_var_init_decl_c`、`structured_var_init_decl_c`：單一變數/陣列/結構宣告

### (D) 程式組織單元（POU）
- `function_declaration_c`：函式宣告
- `function_block_declaration_c`：功能塊宣告
- `program_declaration_c`：程式宣告

### (E) 語句與表達式
- `assignment_statement_c`：賦值語句
- `if_statement_c`、`case_statement_c`、`for_statement_c`、`while_statement_c`、`repeat_statement_c`：流程控制
- `add_expression_c`、`sub_expression_c`、`mul_expression_c`、`div_expression_c` 等：運算式
- `function_invocation_c`、`fb_invocation_c`：函式/功能塊呼叫

### (F) IL、SFC、FBD、LD 特有節點
- `LD_operator_c`、`ST_operator_c`、`JMP_operator_c` 等：IL 指令
- `step_c`、`transition_c`、`action_c`：SFC 元素
- 其他如 `sequential_function_chart_c`、`sfc_network_c` 等

### (G) 配置與資源
- `configuration_declaration_c`、`resource_declaration_c`、`task_configuration_c`：配置、資源、任務

---

## 4. AST 節點的設計特點

- **所有節點皆繼承自 symbol_c**，支援多型與 visitor 模式。
- **位置資訊與註記**：每個節點都可攜帶來源位置、型別、作用域、常數值等資訊。
- **巨集自動展開**：利用 SYM_TOKEN、SYM_REFx、SYM_LIST 巨集，快速定義大量結構一致的 AST 節點類別，減少重複程式碼。
- **清單節點**：list_c 及 SYM_LIST 支援語法中多重元素（如變數清單、語句清單）的表示。
- **可擴充性**：可輕易新增新語法結構或語言特性。

---

## 5. 小結

`stage1_2` 的 AST 結構設計非常現代化且模組化，所有語法節點都以 symbol_c 為基底，並透過巨集自動產生具體類別。這種設計讓 matiec 能夠完整描述 IEC 61131-3 的所有語法特性，並為後續語意分析、型別檢查、程式碼產生等階段提供強大基礎。

如需查詢某一語法結構的 AST 節點名稱或成員，只需查閱 absyntax.def 及 absyntax.hh，即可快速定位。這種設計也方便日後維護與擴充。