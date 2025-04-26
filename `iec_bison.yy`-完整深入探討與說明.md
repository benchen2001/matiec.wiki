好的，我們來完整深入探討 matiec 編譯器 `stage1_2` 目錄下的 `iec_bison.yy` 檔案。這個檔案是使用 Bison（GNU 版本的 YACC）工具定義 IEC 61131-3 語言語法的核心檔案，負責編譯過程的第二階段：語法分析。

---

## `iec_bison.yy` 完整深入探討與說明

### 一、檔案角色與目的

- **角色**：語法分析器（Parser）的定義檔。
- **目的**：
    1.  **定義語法規則**：描述 IEC 61131-3 語言（包括 ST, IL, LD, FBD, SFC 的共同結構以及各自的特定語法）的合法結構。
    2.  **接收標記流**：從詞法分析器（由 `iec_flex.ll` 生成）接收標記（token）。
    3.  **驗證語法**：檢查標記流是否符合定義的語法規則。
    4.  **構建抽象語法樹 (AST)**：當語法規則成功匹配時，執行相應的動作（Action），通常是呼叫 `ast_build.cc` 中的函數來創建和連接 AST 節點。
    5.  **錯誤報告**：當遇到不符合語法規則的標記序列時，呼叫 `yyerror` 函數報告語法錯誤。

### 二、Bison 檔案結構

`iec_bison.yy` 遵循標準的 Bison/YACC 檔案結構：

1.  **C/C++ 宣告區 (`%{ ... %}`)**
    - 包含必要的頭文件，如：
        - `<stdio.h>`, `<string.h>` 等標準 C 函式庫。
        - `absyntax.hh`: 定義 AST 節點類別（`symbol_c`, `token_c`, `list_c` 及具體節點）。
        - `ast_build.hh`: 提供創建 AST 節點的輔助函數（如 `new_identifier`, `new_assignment_statement` 等）。
        - `parser_helper.hh`: 可能包含語法分析器特定的輔助函數或資料結構。
        - `annotable.hh`: 用於位置追蹤和註解。
    - 定義語法分析器所需的外部變數和函數原型，例如：
        - `extern int yylex();`: 詞法分析器函數。
        - `extern char *yytext;`: 當前匹配的詞彙單元文本。
        - `extern FILE *yyin;`: 輸入檔案指標。
        - `extern location_t yylloc;`: 當前標記的位置資訊（由 `iec_flex.ll` 維護）。
        - `void yyerror(const char *s);`: 語法錯誤報告函數。
    - 可能包含全域變數（如 `error_count`）。

2.  **Bison 宣告區 (`%token`, `%type`, `%start`, 優先級/結合性宣告)**
    - **`%token`**: 定義終端符號（Terminal Symbols），即詞法分析器返回的標記類型。這些名稱必須與 `iec_flex.ll` 中返回的標記一致。
        - 關鍵字：`FUNCTION_BLOCK`, `VAR_INPUT`, `END_VAR`, `IF`, `THEN`, `ELSE`, `END_IF`, `ASSIGN` (`:=`), `REAL_TYPE`, `INT_TYPE`, `BOOL_TYPE` 等。
        - 運算符：`ADD` (`+`), `SUB` (`-`), `MUL` (`*`), `DIV` (`/`), `GT` (`>`), `LT` (`<`), `EQ` (`=`), `NE` (`<>`) 等。
        - 常數：`INTEGER_CONSTANT`, `REAL_CONSTANT`, `STRING_CONSTANT` 等。
        - 識別字：`IDENTIFIER`。
    - **`%type`**: 定義非終端符號（Non-terminal Symbols）的語義值（Semantic Value）類型。在 matiec 中，這通常是 `symbol_c*`（指向 AST 節點的指標），表示每個語法結構對應一個 AST 節點。
        - 範例：`%type <symbol_c_ptr> function_block_declaration statement assignment_statement expression variable`
    - **`%start`**: 指定語法的起始符號（Start Symbol），即整個程式碼的最高層語法結構（例如 `iec_source_text` 或類似名稱）。
    - **優先級與結合性**: 使用 `%left`, `%right`, `%nonassoc` 定義運算符的優先級和結合性，以解決表達式解析中的歧義。例如：
        ```yacc
        %left OR_OP XOR_OP
        %left AND_OP
        %left EQ NE
        %left LT GT LE GE
        %left ADD SUB
        %left MUL DIV MOD
        %right EXP /* 冪運算通常是右結合 */
        %nonassoc UMINUS /* 一元負號 */
        ```
        （順序通常是從低優先級到高優先級）

3.  **語法規則區 (`%% ... %%`)**
    - 這是檔案的核心，定義了語言的文法。
    - **規則格式**: `nonterminal : component1 component2 ... { action } | alternative_production { action } ;`
    - **`nonterminal`**: 非終端符號的名稱。
    - **`component`**: 可以是終端符號（`%token` 定義的）或另一個非終端符號。
    - **`{ action }`**: C/C++ 程式碼塊，在該產生式（production）成功匹配時執行。
        - **語義值傳遞**:
            - `$$`: 代表左側 `nonterminal` 的語義值（通常是新創建的 AST 節點指標）。
            - `$1`, `$2`, `$n`: 代表右側第 1、2、n 個 `component` 的語義值（通常是子節點的 AST 指標或詞彙單元的 `token_c*`）。
        - **AST 構建**: 動作的主要工作是呼叫 `ast_build.cc` 中的函數創建 AST 節點。
            - `$$ = new_some_node($1, $2, ...);`
        - **位置資訊處理**: 通常會結合子節點的位置資訊來設定新節點的位置。可能使用輔助函數 `combine_locations($$, $1, $n)` 或直接設定 `$$->first_line = $1->first_line;` 等。
    - **範例規則 (對應 average_st.txt)**:
        ```yacc
        function_block_declaration
            : FUNCTION_BLOCK IDENTIFIER var_declarations_list function_block_body END_FUNCTION_BLOCK
              { $$ = new_function_block_declaration($2, NULL /* return type */, $3, $4);
                combine_locations($$, $1, $5); /* 假設 $1 是 FUNCTION_BLOCK token */
              }
            ;

        assignment_statement
            : variable ASSIGN expression ';'
              { $$ = new_assignment_statement($1, $3);
                combine_locations($$, $1, $4); /* 假設 $4 是 ';' token */
              }
            ;

        if_statement
            : IF expression THEN statement_list else_clause END_IF ';'
              { $$ = new_if_statement($2, $4, $5);
                combine_locations($$, $1, $7);
              }
            ;

        else_clause
            : /* empty */ { $$ = NULL; }
            | ELSE statement_list { $$ = $2; }
            ;

        expression
            : expression ADD expression
              { $$ = new_add_expression($1, $3);
                combine_locations($$, $1, $3);
              }
            | expression SUB expression
              { $$ = new_sub_expression($1, $3);
                combine_locations($$, $1, $3);
              }
            | expression MUL expression
              { $$ = new_mul_expression($1, $3);
                combine_locations($$, $1, $3);
              }
            | expression DIV expression
              { $$ = new_div_expression($1, $3);
                combine_locations($$, $1, $3);
              }
            | variable
              { $$ = $1; }
            | constant
              { $$ = $1; }
            | fb_invocation /* 功能塊呼叫也可以是表達式的一部分，如果它有返回值 */
              { $$ = $1; }
            | '(' expression ')'
              { $$ = $2;
                combine_locations($$, $1, $3); /* 假設 $1, $3 是括號 token */
              }
            ;

        variable
            : IDENTIFIER
              { $$ = new_symbolic_variable($1); }
            | variable '.' IDENTIFIER
              { $$ = new_structured_variable($1, $3);
                combine_locations($$, $1, $3);
              }
            ;

        fb_invocation /* 功能塊呼叫語句/表達式 */
            : variable '(' param_assignment_list ')'
              { $$ = new_fb_invocation($1, $3);
                combine_locations($$, $1, $4);
              }
            ;

        param_assignment_list
            : /* empty */ { $$ = new_param_assignment_list(); }
            | non_empty_param_assignment_list { $$ = $1; }
            ;

        non_empty_param_assignment_list
            : param_assignment
              { $$ = new_param_assignment_list($1); }
            | non_empty_param_assignment_list ',' param_assignment
              { $$ = add_element_to_list($1, $3); } /* 假設有此輔助函數 */
            ;

        param_assignment
            : IDENTIFIER ASSIGN expression /* 具名參數 */
              { $$ = new_param_assignment($1, $3); }
            | /* 可能還有輸出參數的語法 => variable */
            ;
        ```
        *(注意：以上規則是根據 average_st.txt 簡化和推測的，實際 `iec_bison.yy` 會更複雜以涵蓋所有 IEC 61131-3 語法)*

4.  **附加 C/C++ 程式碼區 (可選)**
    - **`yyerror(const char *s)`**: 必須實現的錯誤處理函數。它接收一個描述錯誤的字串 `s`（通常是 "syntax error"）。
        - 理想的實現應該利用 `yylloc` 提供的行號和列號，以及 `yytext`（當前讀到的標記），輸出更具體的錯誤訊息，例如：
          ```c
          void yyerror(const char *s) {
            fprintf(stderr, "%s:%d:%d: error: %s near '%s'\n",
                    yylloc.first_file ? yylloc.first_file : "input",
                    yylloc.first_line, yylloc.first_column,
                    s, yytext);
            error_count++; // 增加錯誤計數
          }
          ```
    - 可能包含 `main` 函數（如果需要獨立測試語法分析器）或其他輔助函數。

### 三、工作流程

1.  **啟動**：外部程式（如 `main.cc`）呼叫 `yyparse()` 函數啟動語法分析。
2.  **請求標記**：`yyparse()` 內部需要標記時，會呼叫 `yylex()`。
3.  **獲取標記**：`yylex()`（由 `iec_flex.ll` 生成）讀取輸入，匹配詞法規則，返回標記的類型（`%token` 定義的整數），並將標記的語義值（如字串值）存入 `yylval`，位置資訊存入 `yylloc`。
4.  **移入/歸約 (Shift/Reduce)**：Bison 維護一個內部堆疊。根據當前的狀態和讀入的標記，執行以下操作之一：
    - **移入 (Shift)**：將標記壓入堆疊，進入下一個狀態。
    - **歸約 (Reduce)**：發現堆疊頂部的符號序列匹配了某個語法規則的右側。執行以下步驟：
        a.  從堆疊中彈出與規則右側對應的符號。
        b.  執行該規則關聯的動作 (`{ ... }`)，計算出左側非終端符號的語義值 (`$$`)，通常是創建一個新的 AST 節點。
        c.  將代表左側非終端符號的狀態和其語義值 (`$$`) 壓入堆疊。
5.  **接受 (Accept)**：當讀到輸入結束符號，並且堆疊狀態允許接受時，表示語法分析成功。`yyparse()` 返回 0。最終的 AST 根節點通常儲存在一個全域變數中或透過 `$$` 在起始規則中返回。
6.  **錯誤 (Error)**：如果在某個狀態下，當前讀入的標記無法進行移入或歸約，則發生語法錯誤。Bison 會呼叫 `yyerror("syntax error")`，並嘗試進行錯誤恢復（如果定義了錯誤恢復規則）。如果無法恢復，`yyparse()` 終止並返回非零值。

### 四、與其他元件的關係

- **`iec_flex.ll` (Lexer)**：提供標記流 (`yylex`)、標記文本 (`yytext`) 和位置 (`yylloc`)。`%token` 宣告必須與 Lexer 返回的標記一致。
- **`absyntax.hh`/`.def` (AST Nodes)**：定義了 Parser 在動作中創建的目標資料結構。
- **`ast_build.cc`/`.hh` (AST Builders)**：提供了創建 AST 節點的工廠函數，被 Parser 的動作程式碼呼叫。
- **`main.cc` (Driver)**：呼叫 `yyparse()` 啟動整個解析過程，並處理最終的 AST 或錯誤。

### 五、總結

`iec_bison.yy` 是 matiec 編譯器前端的核心，它精確定義了 IEC 61131-3 的語法結構。透過 Bison 工具，它將形式化的語法規則轉換為高效的 LALR(1) 語法分析器程式碼。其主要職責是驗證程式碼的語法正確性，並在驗證過程中，透過執行嵌入在規則中的動作，逐步構建出程式碼的抽象語法樹 (AST) 表示。這個 AST 是後續語意分析、型別檢查和程式碼生成階段的基礎。理解 `iec_bison.yy` 的語法規則和動作對於理解 matiec 如何解析和內部表示 IEC 程式碼至關重要。