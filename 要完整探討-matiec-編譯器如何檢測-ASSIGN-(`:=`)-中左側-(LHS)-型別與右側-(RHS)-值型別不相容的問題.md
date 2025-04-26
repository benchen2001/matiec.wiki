要完整探討 matiec 編譯器如何檢測 ASSIGN (`:=`) 中左側 (LHS) 型別與右側 (RHS) 值型別不相容的問題，我需要先檢查 `iec_bison.yy` 檔案和相關的型別檢查機制。

首先，讓我查看 `iec_bison.yy` 檔案的內容：讓我繼續查看更多內容，特別是與 ASSIGN 相關的部分：讓我繼續查找 ASSIGN 相關的語法定義和型別檢查代碼：讓我找到 assignment_statement 的具體定義：現在找到 `assignment_statement` 的具體定義：現在讓我查看型別檢查部分，首先看 Stage 3 中的類型檢查實現：讓我深入查看填充型別資訊和型別檢查的實現：現在讓我看看型別相容性檢查和型別窄化的實現：讓我檢查 stage3 目錄下有哪些檔案：讓我看看 stage3.cc 文件以了解整個 stage3 的執行過程：基於以上對源代碼的分析，我可以提供對於 matiec 編譯器中 ASSIGN 運算符型別相容性檢查的完整探討：

# matiec 編譯器中 ASSIGN (`:=`) 型別相容性檢查機制

## 一、語法解析階段 (Stage 1-2, iec_bison.yy)

在 iec_bison.yy 中，ASSIGN (`:=`) 運算符僅作為語法標記被定義和處理。這個階段不會進行任何型別檢查，它的主要工作是建立抽象語法樹 (AST)。

### 1. 語法定義
```yacc
assignment_statement:
  variable ASSIGN expression
  {$$ = new assignment_statement_c($1, $3, locloc(@$));}
```

該規則表示賦值語句由一個變數、ASSIGN 標記和一個表達式組成。語法匹配成功後，會創建一個 `assignment_statement_c` 節點，其中：
- `$1` 是左值（變數）的AST節點
- `$3` 是右值（表達式）的AST節點
- `locloc(@$)` 是此語句的位置資訊

### 2. 錯誤處理
```yacc
| error ASSIGN expression
  {$$ = NULL; print_err_msg(locf(@1), locl(@1), "invalid variable before ':=' in ST assignment statement."); yyerrok;}
| variable ASSIGN error
  {$$ = NULL;
   if (is_current_syntax_token()) {print_err_msg(locl(@2), locf(@3), "no expression defined after ':=' in ST assignment statement.");}
```

這些規則處理語法錯誤，例如無效的變數或缺少表達式，但仍然僅限於語法層面。

## 二、型別檢查機制 (Stage 3)

型別檢查發生在 Stage 3，它分為多個步驟：

### 1. 型別候選收集 (fill_candidate_datatypes.cc)
```cpp
void *fill_candidate_datatypes_c::visit(assignment_statement_c *symbol) {
  symbol->l_exp->accept(*this);  // 遞迴訪問左側，填充候選型別
  symbol->r_exp->accept(*this);  // 遞迴訪問右側，填充候選型別
  
  // 檢查左右兩側型別相容性
  for (unsigned int i = 0; i < symbol->l_exp->candidate_datatypes.size(); i++) {
    for(unsigned int j = 0; j < symbol->r_exp->candidate_datatypes.size(); j++) {
      left_type = symbol->l_exp->candidate_datatypes[i];
      right_type = symbol->r_exp->candidate_datatypes[j];
      if (get_datatype_info_c::is_type_equal(left_type, right_type))
        add_datatype_to_candidate_list(symbol, left_type);
    }
  }
}
```

此階段：
1. 遞迴訪問左值和右值，確定每個部分的可能型別（`candidate_datatypes`）
2. 比較左值和右值的每個候選型別組合
3. 當發現相容型別時，將其添加到賦值語句的候選型別列表中

### 2. 型別窄化 (narrow_candidate_datatypes.cc)
```cpp
void *narrow_candidate_datatypes_c::visit(assignment_statement_c *symbol) {
  if (symbol->candidate_datatypes.size() == 1) {
    symbol->datatype = symbol->candidate_datatypes[0];
    symbol->l_exp->datatype = symbol->datatype;
    symbol->r_exp->datatype = symbol->datatype;
  }
  symbol->l_exp->accept(*this);
  symbol->r_exp->accept(*this);
  return NULL;
}
```

此階段：
1. 如果賦值語句只有一個候選型別，則將該型別確定為最終型別
2. 同時設定左值和右值的最終型別
3. 遞迴處理左值和右值中的任何表達式

### 3. 型別錯誤報告 (print_datatypes_error.cc)
```cpp
void *print_datatypes_error_c::visit(assignment_statement_c *symbol) {
  symbol->l_exp->accept(*this);
  symbol->r_exp->accept(*this);
  if ((!get_datatype_info_c::is_type_valid(symbol->l_exp->datatype)) &&
      (!get_datatype_info_c::is_type_valid(symbol->r_exp->datatype)) &&
      (symbol->l_exp->candidate_datatypes.size() > 0)  &&
      (symbol->r_exp->candidate_datatypes.size() > 0))
    STAGE3_ERROR(0, symbol, symbol, "Incompatible data types for ':=' operation.");
  return NULL;
}
```

此階段：
1. 檢查左右兩側是否都有有效的型別
2. 如果兩側都有候選型別但沒有找到共同相容型別，報告型別錯誤

### 4. 左值檢查 (lvalue_check.cc)
```cpp
void *lvalue_check_c::visit(assignment_statement_c *symbol) {
  verify_is_lvalue(symbol->l_exp);  // 確認左側是可賦值的變數
  symbol->r_exp->accept(*this);     // 檢查右側表達式
  return NULL;
}
```

此階段：
確保左值是一個合法的可賦值對象（如變數、陣列元素或結構成員）

## 三、型別相容性規則詳解

matiec 編譯器中的型別相容性規則主要實現在 `get_datatype_info_c::is_type_equal()` 函數中：

### 基本規則

1. **完全相同型別**：如 `INT := INT`、`REAL := REAL`、`BOOL := BOOL` 等始終允許
   
2. **數值型別轉換**：
   - `INT` 到 `REAL` 的隱式轉換允許 (如 `REAL := INT`)
   - `REAL` 到 `INT` 的轉換不允許，需要顯式轉換函數 (如 `INT := REAL_TO_INT(REAL_VAR)`)
   
3. **布林型別**：
   - 布林值僅與布林值相容
   - 數值無法隱式轉換為布林值

4. **陣列和結構體**：
   - 必須維度、大小和結構完全匹配
   - 元素型別也必須相容

5. **字串型別**：
   - `STRING` 和 `WSTRING` 不互相相容
   - 長度不同的同類型字串通常允許賦值（長度截斷）

### 型別檢查實例 (基於 average_st.txt 範例)

以範例中的賦值語句為例：

1. `SUM := SUM - FIFO.XOUT;`
   - `SUM` 型別是 `REAL`
   - `SUM - FIFO.XOUT` 計算結果型別是 `REAL`
   - 型別相容，檢查通過

2. `FIFO (RUN := RUN , XIN := XIN, N := N);`
   - `RUN` 參數型別是 `BOOL`，傳入 `RUN` 也是 `BOOL`
   - `XIN` 參數型別是 `REAL`，傳入 `XIN` 也是 `REAL`
   - `N` 參數型別是 `INT`，傳入 `N` 也是 `INT`
   - 全部型別相容，檢查通過

3. 如果程式碼寫成 `RUN := 5.0;`：
   - `RUN` 型別是 `BOOL`
   - `5.0` 是 `REAL` 型別常數
   - `BOOL` 與 `REAL` 不相容
   - 檢查失敗，報告 "Incompatible data types for ':=' operation."

## 四、完整檢查流程

完整的檢查流程依賴於 stage3.cc 中的調用順序：

```cpp
int stage3(symbol_c *tree_root, symbol_c **ordered_tree_root) {
  int error_count = 0;
  error_count += enum_declaration_check(tree_root);
  error_count += flow_control_analysis(tree_root);
  error_count += constant_propagation(tree_root);
  error_count += declaration_safety(tree_root);
  error_count += type_safety(tree_root);       // 型別檢查發生在此階段
  error_count += lvalue_check(tree_root);      // 左值檢查
  error_count += array_range_check(tree_root);
  error_count += case_elements_check(tree_root);
  error_count += remove_forward_dependencies(tree_root, ordered_tree_root);
  
  if (error_count > 0) {
    fprintf(stderr, "%d error(s) found. Bailing out!\n", error_count); 
    return -1;
  }
  return 0;
}
```

## 五、結論

matiec 編譯器中 ASSIGN (`:=`) 賦值語句的型別檢查是在編譯器的第三階段（語意分析階段）完成的，而不是在 iec_bison.yy（第一、二階段，語法分析）中處理。這符合現代編譯器的設計原則，即將語法分析和語意分析分開。

型別檢查過程分為多個階段：型別候選收集、窄化候選型別、錯誤報告和左值檢查，每個階段都處理賦值語句的不同方面。這種設計使得編譯器能夠提供準確的型別錯誤信息，同時也使編譯器結構更加模組化和可維護。

當出現型別不相容的賦值（如嘗試將 `REAL` 賦值給 `BOOL`）時，編譯器會在 Stage 3 的型別檢查階段捕獲這個錯誤並生成適當的錯誤訊息，而不是在語法分析階段。

找到 1 種授權類型的類似代碼