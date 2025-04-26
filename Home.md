Welcome to the matiec wiki!
好的，iec_bison.yy 這個檔案的語法定義可以大致分為以下幾類，主要是依循 IEC 61131-3 標準的章節結構：

1.  **檔案標頭與宣告 (`%{ ... %}`)** (行 73-230):
    *   包含必要的 C/C++ 標頭檔 (如 `string.h`, `annotable.hh`, absyntax.hh 等)。
    *   宣告 Flex 產生的詞法分析函數 `yylex()`。
    *   宣告錯誤處理函數 `yyerror()`。
    *   定義 Bison 的選項 (如 `YYERROR_VERBOSE`, `YYDEBUG`)。
    *   宣告一些全域變數，用於控制解析器的行為 (如 `allow_function_overloading`, `tree_root`)。
    *   宣告一些輔助函數 (如 `il_operator_c_2_identifier_c`)。

2.  **Bison 宣告區** (行 233 - 約 500 行，未完全顯示):
    *   `%code requires`: 定義 YYLTYPE 結構，用於儲存位置資訊。
    *   `%union`: 定義語法分析過程中不同符號 (token 和 non-terminal) 可能關聯的值的類型。這通常是一個 C union，包含指向不同 AST 節點類別的指標 (如 `symbol_c*`, `list_c*`, `identifier_c*`) 或基本類型 (如 `char*`)。
    *   `%token`: 宣告終端符號 (Terminal Symbols)，也就是詞法分析器 (Flex) 會產生的 token。這些 token 代表語言的關鍵字 (如 `IF`, `THEN`, `END_IF`)、運算符 (`+`, `-`, `*`, `/`)、常數、識別字等。許多 token 帶有關聯的類型 (如 `<ID>`)，表示它們會攜帶一個值 (例如識別字的名稱字串)。
    *   `%type`: 宣告非終端符號 (Non-terminal Symbols)，也就是語法規則中由其他符號組成的中間結構。它們也帶有關聯的類型 (如 `<leaf>`, `<list>`)，表示它們在語法樹中對應的節點類型。
    *   **分類依據 IEC 標準章節 (註解中常有提示)**:
        *   **B 1.1 字母、數字與識別字**: `identifier_token`, `identifier`
        *   **B 1.2 常數**: `constant`, `numeric_literal`, `integer_literal`, `real_literal`, `boolean_literal`, `character_string`, `time_literal` (包含 Duration, Time of day, Date 等細項)
        *   **B 1.3 資料類型**: `data_type_name`, `elementary_type_name`, `generic_type_name`, `derived_type_name` (包含 `simple_type_name`, `subrange_type_name`, `enumerated_type_name`, `array_type_name`, `structure_type_name`, `string_type_name`, `ref_type_name`)
        *   **B 1.4 變數**: `variable`, `symbolic_variable`, `multi_element_variable` (包含 `array_variable`, `structured_variable`)
        *   **B 1.5 POU (程式組織單元)**: `function_declaration`, `function_block_declaration`, `program_declaration`, `poutype_identifier`
        *   **B 1.6 SFC (順序功能圖)**: `sfc`, `step`, `transition`, `action`
        *   **B 1.7 配置元素**: `configuration_declaration`, `resource_declaration`, `task_declaration`
        *   **B 2 IL (指令列表)**: `il_instruction`, `il_operator`, `il_operand`
        *   **B 3 ST (結構化文字)**: `statement_list`, `if_statement`, `case_statement`, `for_statement`, `while_statement`, `repeat_statement`, `expression`
        *   **擴充/非標準語法**: 如 Pragma (`disable_code_generation_pragma`), `EN`, `ENO`, `REF`, `DREF` 等。
        *   **錯誤檢查規則**: 檔案中也包含許多標記為 `ERROR_CHECK_BEGIN`/`END` 的規則，用於捕捉常見的語法錯誤。

3.  **語法規則區 (`%% ... %%`)** (約 500 行之後，未顯示):
    *   這是 Bison 檔案的核心，定義了語言的產生式規則 (Production Rules)。
    *   規則的形式通常是 `non_terminal : symbol1 symbol2 ... { C/C++ action code } ;`。
    *   每一條規則描述了如何將右側的符號序列歸約 (reduce) 成左側的非終端符號。
    *   `{ C/C++ action code }` 部分定義了在成功匹配並歸約一條規則時執行的動作，最主要的動作就是建立抽象語法樹 (AST) 的節點，通常是透過 `new` 關鍵字創建 absyntax.hh 中定義的類別實例，並將子節點連接起來。位置資訊 (`@$`, `@1`, `@2` 等) 也在此處傳遞給 AST 節點。

4.  **輔助 C/C++ 程式碼區 (Epilogue)** (檔案末尾，`%%` 之後):
    *   定義 `yyerror()` 函數，用於處理語法錯誤並輸出錯誤訊息。
    *   定義在標頭區宣告的其他輔助函數。
    *   可能包含其他與語法解析相關的 C/C++ 實現。

透過這些分類，你可以更好地理解 iec_bison.yy 如何定義 IEC 61131-3 語言的語法，並最終生成用於建構 AST 的語法解析器。