好的，在 iec_bison.yy 中，當 Bison 成功匹配一個語法規則時，它會執行該規則後面 `{ ... }` 內的 C++ 程式碼，這就是所謂的**動作 (Action)**。這些動作的主要目的就是建立抽象語法樹 (AST) 的節點。

以下是這個過程的關鍵元素和說明，以及一些 ST 相關的程式碼範例（基於 Bison 的通用模式和 iec_bison.yy 的結構）：

1.  **`$$`**: 代表當前規則左側非終端符號的值。在動作程式碼中，我們通常會將新創建的 AST 節點的指標賦值給 `$$`，這樣這個節點就可以被更高層的規則使用。

2.  **`$1`, `$2`, `$3`, ...**: 代表當前規則右側從左到右第 1、2、3... 個符號 (終端符或非終端符) 的值。如果這些符號本身是非終端符，它們的值通常是指向已經建立好的子 AST 節點的指標。

3.  **`@$`**: 代表當前規則左側非終端符號的位置資訊 (YYLTYPE)。
4.  **`@1`, `@2`, `@3`, ...**: 代表當前規則右側第 1、2、3... 個符號的位置資訊 (YYLTYPE)。
5.  **`locloc`, `locf`, `locl` 宏**: 這些是在 iec_bison.yy (行 136-138) 中定義的宏，用於方便地從位置資訊結構 (`@1`, `@$`, etc.) 中提取起始行號、列號、檔案名、結束行號等，並傳遞給 AST 節點的建構子。
6.  **`new ClassName_c(...)`**: 這是實際創建 AST 節點的地方。`ClassName_c` 是在 absyntax.hh 中定義的類別名稱 (例如 `assignment_statement_c`, `if_statement_c`, `binary_expression_c`)。建構子會接收必要的子節點指標和位置資訊。

---

**範例說明:**

**A. 賦值語句 (`assignment_statement`)**

*   **語法規則 (可能)**:
    ```bison
    assignment_statement : variable T_ASSIGN expression
        { $$ = new assignment_statement_c(locloc(@$), $1, $3); }
    ;
    ```
*   **說明**:
    *   當 Bison 匹配到 `variable := expression` 這個模式時：
        *   `$1` 持有指向 `variable` 對應的 AST 節點 (可能是 `symbolic_variable_c`, `array_variable_c` 等) 的指標。
        *   `$3` 持有指向 `expression` 對應的 AST 節點 (`expression_c` 的子類) 的指標。
        *   `locloc(@$)` 提取整個賦值語句的起始和結束位置資訊。
        *   `new assignment_statement_c(locloc(@$), $1, $3)`: 創建一個新的 `assignment_statement_c` 節點，將變數節點 (`$1`) 和表達式節點 (`$3`) 作為其子節點，並記錄位置資訊。
        *   `$$ = ...`: 將新創建的賦值語句節點的指標賦值給 `assignment_statement` 這個非終端符號，以便它能被包含它的 `statement` 或 `statement_list` 規則使用。

**B. IF 語句 (`if_statement`)**

*   **語法規則 (簡化)**:
    ```bison
    if_clause : IF expression THEN statement_list
        { $$ = new list_c(locloc(@$), 2); $$->elements[0] = $2; $$->elements[1] = $4; }
    ;
    elsif_clause_list : /* empty */ { $$ = new list_c(); }
                      | elsif_clause_list ELSIF expression THEN statement_list
        { $1->add_element(new list_c(locloc(@$), 2)); $1->last_element()->elements[0] = $3; $1->last_element()->elements[1] = $5; $$ = $1; }
    ;
    else_clause : /* empty */ { $$ = NULL; }
                | ELSE statement_list { $$ = $2; }
    ;
    if_statement : if_clause elsif_clause_list else_clause END_IF
        { $$ = new if_statement_c(locloc(@$), $1, $2, $3); }
    ;
    ```
*   **說明**:
    *   這個例子比較複雜，它將 IF 語句分解成幾個部分來處理 `ELSIF` 和 `ELSE`。
    *   `if_clause` 規則創建一個包含條件 (`$2`) 和 THEN 語句列表 (`$4`) 的臨時列表 (`list_c`)。
    *   `elsif_clause_list` 規則遞迴地建立一個包含所有 `ELSIF` 條件和語句列表的列表。
    *   `else_clause` 規則處理可選的 `ELSE` 語句列表。
    *   最後，`if_statement` 規則使用 `new if_statement_c(...)` 創建最終的 `if_statement_c` 節點，將之前創建的 `if_clause` 列表、`elsif_clause_list` 和 `else_clause` (可能是 NULL) 組合起來。

**C. 二元表達式 (例如 `OR`)**

*   **語法規則 (可能)**:
    ```bison
    expression : expression OR xor_expression
        { $$ = new binary_expression_c(locloc(@$), $1, $2->value, $3); }
        /* 注意: $2->value 假設 OR token 帶有一個代表運算符本身的字串值 */
               | xor_expression
        { $$ = $1; } /* 如果沒有 OR，直接使用下一級表達式的節點 */
    ;
    ```
*   **說明**:
    *   當匹配到 `expression OR xor_expression` 時：
        *   `$1` 是左操作數的 AST 節點。
        *   `$2` 是 `OR` token，這裡假設它有一個 `value` 成員儲存 "OR" 字串 (或者是一個枚舉值)。
        *   `$3` 是右操作數的 AST 節點。
        *   `new binary_expression_c(...)` 創建一個二元表達式節點，儲存左右操作數和運算符。
        *   `$$ = ...` 將新節點賦值給 `expression`。
    *   當只匹配到 `xor_expression` 時，表示沒有 `OR` 運算，直接將 `xor_expression` 的 AST 節點 (`$1`) 傳遞上去 (`$$ = $1`)。

**D. 函數調用 (`function_call`)**

*   **語法規則 (簡化)**:
    ```bison
    function_call : identifier '(' param_assignment_list_or_empty ')'
        { $$ = new function_call_c(locloc(@$), $1, $3); }
    ;
    param_assignment_list_or_empty : /* empty */ { $$ = new list_c(); }
                                   | param_assignment_list { $$ = $1; }
    ;
    /* param_assignment_list 和 param_assignment 規則會建立 param_assignment_list_c 和 param_assignment_c 節點 */
    ```
*   **說明**:
    *   當匹配到 `identifier(...)` 時：
        *   `$1` 是函數名的 `identifier_c` 節點。
        *   `$3` 是參數列表的 AST 節點 (`param_assignment_list_c`)，如果沒有參數則是一個空的 `list_c`。
        *   `new function_call_c(...)` 創建函數調用節點。
        *   `$$ = ...` 將新節點賦值給 `function_call`。

這些範例展示了 Bison 動作如何利用 `$`, `@` 符號和 `new` 運算符來逐步構建代表 ST 程式碼結構的抽象語法樹。每個 AST 節點都包含了其類型、子節點以及原始碼中的位置資訊。