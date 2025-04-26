好的，我們來分析 iec_bison.yy 中定義的、與結構化文字 (ST) 相關的**關鍵字 (Keywords)**，說明它們的用途，並查找是否有直接對應的輔助函數。

**重要說明**:

*   關鍵字是語言中具有特殊意義的保留字，不能用作變數名等識別字。
*   iec_bison.yy 中使用 `%token` 來宣告這些關鍵字。
*   許多運算符（如 `+`, `-`, `=`, `<>`）雖然也是語言的一部分，但通常不被視為傳統意義上的「關鍵字」，它們有自己的 token 定義或直接在規則中使用。
*   **輔助函數**: 如先前分析，iec_bison.yy 標頭區宣告的輔助函數主要是通用的或與 IL 相關的。處理 ST 關鍵字的邏輯主要嵌入在語法規則的**動作 (Action)** `{...}` 中，用於建立 AST 節點，而不是通過獨立的輔助函數來處理每個關鍵字。

---

### **ST 關鍵字、用途及相關處理**

以下是根據 iec_bison.yy 的 `%token` 宣告和 ST 語法規則推斷出的主要 ST 關鍵字：

| 關鍵字        | `%token` (可能) | 用途說明                                                                 | 對應的處理/AST 節點 (概念性)                                                                                                |
| :------------ | :-------------- | :----------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| **控制流**    |                 |                                                                          |                                                                                                                             |
| `IF`          | `IF`            | 開始一個條件語句塊。                                                         | 標識 `if_statement_c` 的開始。                                                                                              |
| `THEN`        | `THEN`          | `IF` 或 `ELSIF` 條件為真時，執行其後的語句塊。                               | 分隔條件表達式和 `THEN` 語句塊。                                                                                            |
| `ELSIF`       | `ELSIF`         | 在 `IF` 語句中，提供一個額外的條件分支。                                       | 標識 `if_statement_c` 中的一個 `ELSIF` 分支。                                                                               |
| `ELSE`        | `ELSE`          | 在 `IF` 或 `CASE` 語句中，提供所有其他條件都不滿足時執行的預設語句塊。             | 標識 `if_statement_c` 或 `case_statement_c` 中的 `ELSE` 分支。                                                              |
| `END_IF`      | `END_IF`        | 結束一個 `IF` 語句塊。                                                       | 標識 `if_statement_c` 的結束。                                                                                              |
| `CASE`        | `CASE`          | 開始一個多路選擇語句塊。                                                     | 標識 `case_statement_c` 的開始。                                                                                            |
| `OF`          | `OF`            | 在 `CASE` 語句中，分隔選擇表達式和 case 列表。                               | 分隔 `CASE` 表達式和 `case_element_list`。                                                                                  |
| `END_CASE`    | `END_CASE`      | 結束一個 `CASE` 語句塊。                                                     | 標識 `case_statement_c` 的結束。                                                                                            |
| `FOR`         | `FOR`           | 開始一個計數迴圈語句塊。                                                     | 標識 `for_statement_c` 的開始。                                                                                             |
| `TO`          | `TO`            | 在 `FOR` 語句中，指定迴圈控制變數的結束值。                                  | 分隔 `FOR` 控制變數和結束值表達式。                                                                                         |
| `BY`          | `BY`            | 在 `FOR` 語句中，指定迴圈控制變數的步長（可選）。                              | 標識 `for_statement_c` 中的步長表達式。                                                                                     |
| `DO`          | `DO`            | 在 `FOR` 或 `WHILE` 語句中，標識迴圈體的開始。                               | 分隔迴圈控制部分和迴圈體 (`statement_list`)。                                                                               |
| `END_FOR`     | `END_FOR`       | 結束一個 `FOR` 語句塊。                                                      | 標識 `for_statement_c` 的結束。                                                                                             |
| `WHILE`       | `WHILE`         | 開始一個條件前置判斷的迴圈語句塊。                                             | 標識 `while_statement_c` 的開始。                                                                                           |
| `END_WHILE`   | `END_WHILE`     | 結束一個 `WHILE` 語句塊。                                                    | 標識 `while_statement_c` 的結束。                                                                                           |
| `REPEAT`      | `REPEAT`        | 開始一個條件後置判斷的迴圈語句塊（至少執行一次）。                             | 標識 `repeat_statement_c` 的開始。                                                                                          |
| `UNTIL`       | `UNTIL`         | 在 `REPEAT` 語句中，指定迴圈終止的條件。                                     | 分隔迴圈體和終止條件表達式。                                                                                                |
| `END_REPEAT`  | `END_REPEAT`    | 結束一個 `REPEAT` 語句塊。                                                   | 標識 `repeat_statement_c` 的結束。                                                                                          |
| `EXIT`        | `EXIT`          | 立即跳出當前所在的迭代語句 (FOR, WHILE, REPEAT)。                          | 動作中創建 `exit_statement_c`。                                                                                             |
| `RETURN`      | `RETURN`        | 立即從當前的 POU (函數、功能塊、程式) 返回。                                 | 動作中創建 `return_statement_c`。                                                                                             |
| **運算符**    |                 |                                                                          |                                                                                                                             |
| `AND`         | `AND`           | 邏輯與運算符。                                                               | 動作中創建 `binary_expression_c`，運算符為 `AND`。                                                                          |
| `OR`          | `OR`            | 邏輯或運算符。                                                               | 動作中創建 `binary_expression_c`，運算符為 `OR`。                                                                           |
| `XOR`         | `XOR`           | 邏輯異或運算符。                                                             | 動作中創建 `binary_expression_c`，運算符為 `XOR`。                                                                          |
| `NOT`         | `NOT`           | 邏輯非運算符。                                                               | 動作中創建 `unary_expression_c`，運算符為 `NOT`。                                                                           |
| `MOD`         | `MOD`           | 模除 (取餘數) 運算符。                                                       | 動作中創建 `binary_expression_c`，運算符為 `MOD`。                                                                          |
| **常數**      |                 |                                                                          |                                                                                                                             |
| `TRUE`        | `TRUE`          | 布林真值常數。                                                               | 動作中創建 `boolean_literal_c`，值為 true。 (也可能由 `boolean_true_literal_token` 處理)                                    |
| `FALSE`       | `FALSE`         | 布林假值常數。                                                               | 動作中創建 `boolean_literal_c`，值為 false。(也可能由 `boolean_false_literal_token` 處理)                                   |
| `NULL`        | `NULL_token`    | 空引用常數 (IEC 61131-3 v3)。                                               | 動作中創建 `ref_value_null_literal_c`。                                                                                     |
| **其他**      |                 |                                                                          |                                                                                                                             |
| `REF_TO`      | `REF_TO`        | 用於宣告引用類型 (IEC 61131-3 v3)。主要用於類型宣告，但在 ST 中可能與 `REF()` 結合。 | 標識引用類型的宣告。                                                                                                        |
| `EN`          | `EN`            | 功能塊的使能輸入 (Enable Input)。通常在功能塊調用時隱含處理或與特定語法結合。    | 可能影響 `fb_invocation_c` 的建立或後續語意分析。                                                                           |
| `ENO`         | `ENO`           | 功能塊的使能輸出 (Enable Output)。通常在功能塊調用時隱含處理或與特定語法結合。   | 可能影響 `fb_invocation_c` 的建立或後續語意分析。                                                                           |
| **Pragmas**   |                 |                                                                          |                                                                                                                             |
| `{`...`}`     | `pragma_token`  | 編譯器指令 (非標準，但常見)。`matiec` 支持特定的 pragma。                    | 動作中創建 `pragma_c` 或特定 pragma 節點 (如 `disable_code_generation_pragma_c`)。                                        |

---

**總結**:

*   ST 的關鍵字主要用於定義控制流結構 (IF, CASE, FOR, WHILE, REPEAT)、邏輯運算 (AND, OR, XOR, NOT)、模除 (MOD) 以及表示布林和空引用常數 (TRUE, FALSE, NULL)。
*   iec_bison.yy 中**沒有**為每個 ST 關鍵字定義單獨的輔助函數。
*   處理這些關鍵字的邏輯是在 Bison 的**語法規則動作**中實現的，主要是通過創建對應的**抽象語法樹 (AST) 節點**來表示程式碼的結構。例如，遇到 `IF` 就開始構建 `if_statement_c`，遇到 `AND` 就構建 `binary_expression_c` 等。