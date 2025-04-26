根據 iec_bison.yy 的內容，`var_declaration` 相關的語法其實是由一連串的規則組合而成，主要流程如下：

### 1. 變數宣告語法（var_declaration）相關規則

在 IEC 61131-3 的 matiec 編譯器語法中，變數宣告會經過下列幾個重要規則：

- `var1_init_decl`：處理單一變數宣告與初始化
- `simple_spec_init`：處理型別與初始值的結合
- `simple_specification`：處理型別本身
- `constant`：處理常數（初始值）

這些規則會串接起來，讓像 `enable : BOOL := 10;` 這樣的宣告能被正確解析。

### 2. 相關語法片段

以 `simple_spec_init` 為例，根據你提供的內容：

```yacc
simple_spec_init:
  simple_specification
| elementary_type_name ASSIGN constant
    {$$ = new simple_spec_init_c($1, $3, locloc(@$));}
| prev_declared_simple_type_name ASSIGN constant
    {$$ = new simple_spec_init_c($1, $3, locloc(@$));}
/* ...錯誤檢查... */
```

這裡可以看到，當有 `ASSIGN`（即 `:=`）時，會把型別與常數包成一個 `simple_spec_init_c` 節點。

### 3. 如何檢查 `enable : BOOL := 10;` 的型別錯誤

- 在語法分析階段（即 iec_bison.yy），只會把型別與初始值組合起來，並不會直接檢查型別相容性。
- 真正的型別檢查會在後續的語意分析階段（stage3，例如 `datatype_check.cc`）進行。
- 若初始值（如 `10`）與型別（如 `BOOL`）不相容，會在語意分析時比對型別，並呼叫 `print_err_msg` 報錯。

### 4. 錯誤訊息產生

在 iec_bison.c 及 iec_bison.yy 中，當遇到語法錯誤時會呼叫 `print_err_msg`，但型別錯誤則是在後續語意分析時才會呼叫 `print_err_msg`，例如：

```c
print_err_msg(loc, "Type mismatch: cannot assign value of type INT to BOOL");
```

### 5. 小結

- `enable : BOOL := 10;` 這種宣告在語法階段會被正確解析，但在語意分析階段會因型別不符而報錯。
- iec_bison.yy 的設計是先組合型別與初始值，型別檢查交由後續階段處理。
- 若要追蹤錯誤訊息，請搜尋 `print_err_msg` 在 stage3 相關檔案的用法。

如需更深入追蹤型別檢查的細節，可再往 stage3 目錄下的型別檢查相關檔案查找。