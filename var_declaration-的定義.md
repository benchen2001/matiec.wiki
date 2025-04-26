# `var_declaration` 在 iec_bison.yy 中的相關程式碼及說明

根據您提供的 iec_bison.yy 檔案內容，我找到了與 `var_declaration` 相關的程式碼片段。以下是對這些程式碼的分析和說明：

## 1. `var_declaration` 的定義

在檔案中，`var_declaration` 是一個非終端符號 (non-terminal symbol)，定義如下：

```yacc
var_declaration:
  temp_var_decl
| fb_name_decl
;
```

這個定義表示 `var_declaration` 可以是以下兩種形式之一：
- `temp_var_decl`（臨時變數宣告）
- `fb_name_decl`（功能區塊名稱宣告）

## 2. `temp_var_decl` 的定義

`temp_var_decl` 進一步細分為以下形式：

```yacc
temp_var_decl:
  var1_declaration
| array_var_declaration
| structured_var_declaration
| string_var_declaration
;
```

這表示臨時變數宣告可以是：
- 基本變數宣告 (`var1_declaration`)
- 陣列變數宣告 (`array_var_declaration`)
- 結構化變數宣告 (`structured_var_declaration`)
- 字串變數宣告 (`string_var_declaration`)

## 3. `var1_declaration` 的定義

基本變數宣告的定義如下：

```yacc
var1_declaration:
  var1_list ':' simple_specification
	{$$ = new var1_init_decl_c($1, $3, locloc(@$));}
| var1_list ':' subrange_specification
	{$$ = new var1_init_decl_c($1, $3, locloc(@$));}
| var1_list ':' enumerated_specification
	{$$ = new var1_init_decl_c($1, $3, locloc(@$));}
| var1_list ':' ref_spec   /* defined in IEC 61131-3 v3   (REF_TO ...)*/
	{$$ = new var1_init_decl_c($1, $3, locloc(@$));}
/* ERROR_CHECK_BEGIN */
| var1_list simple_specification
	{$$ = NULL; print_err_msg(locl(@1), locf(@2), "':' missing between variable list and simple specification."); yynerrs++;}
| var1_list subrange_specification
	{$$ = NULL; print_err_msg(locl(@1), locf(@2), "':' missing between variable list and subrange specification."); yynerrs++;}
| var1_list enumerated_specification
	{$$ = NULL; print_err_msg(locl(@1), locf(@2), "':' missing between variable list and enumerated specification."); yynerrs++;}
/* ERROR_CHECK_END */
;
```

這個定義描述了基本變數宣告的結構：
- 變數名稱列表 (`var1_list`)
- 冒號 `:`
- 不同類型的規格說明：
  - 簡單規格 (`simple_specification`)
  - 子範圍規格 (`subrange_specification`)
  - 列舉規格 (`enumerated_specification`)
  - 引用規格 (`ref_spec`，IEC 61131-3 v3 中定義的 `REF_TO`)

每一條規則後面的 `{ ... }` 包含了語意動作 (semantic action)，用於建立語法樹節點或進行錯誤處理。`var1_init_decl_c` 是一個用於創建變數宣告語法樹節點的類別建構子。

## 4. `var_declaration_list` 的使用

`var_declaration_list` 是一個用於收集多個 `var_declaration` 的列表：

```yacc
var_declaration_list:
  var_declaration ';'
	{$$ = new var_declaration_list_c(locloc(@$)); $$->add_element($1);}
| var_declaration_list var_declaration ';'
	{$$ = $1; $$->add_element($2);}
/* ERROR_CHECK_BEGIN */
| error ';'
	{$$ = new var_declaration_list_c(locloc(@$)); print_err_msg(locf(@1), locl(@1), "invalid variable(s) declaration."); yyerrok;}
| var_declaration error
	{$$ = new var_declaration_list_c(locloc(@$)); print_err_msg(locl(@1), locf(@2), "';' missing at end of variable(s) declaration."); yyerrok;}
| var_declaration_list var_declaration error
	{$$ = $1; print_err_msg(locl(@2), locf(@3), "';' missing at end of variable(s) declaration."); yyerrok;}
| var_declaration_list error ';'
	{$$ = $1; print_err_msg(locf(@2), locl(@2), "invalid variable(s) declaration."); yyerrok;}
| var_declaration_list ';'
	{$$ = $1; print_err_msg(locf(@2), locl(@2), "unexpected ';' after variable(s) declaration."); yynerrs++;}
/* ERROR_CHECK_END */
;
```

這個列表有兩個主要規則：
1. 單一變數宣告後接分號 (`;`)：創建一個新列表並加入該宣告。
2. 已有的變數宣告列表後接新的變數宣告和分號：將新宣告加入現有列表。

`ERROR_CHECK_BEGIN` 和 `ERROR_CHECK_END` 之間的規則用於錯誤處理，例如：
- 發現無效的變數宣告
- 變數宣告後缺少分號
- 意外的分號等

## 5. `var_declaration` 的使用場景

在 `input_output_declarations` 規則中可以看到 `var_declaration_list` 的使用：

```yacc
input_output_declarations:
/* ERROR_CHECK_BEGIN */
| VAR_IN_OUT END_VAR
	{$$ = NULL; print_err_msg(locl(@1), locf(@2), "no variable declared in in_out variable(s) declaration."); yynerrs++;}
| VAR_IN_OUT error var_declaration_list END_VAR
	{$$ = NULL; print_err_msg(locf(@2), locl(@2), "unexpected token after 'VAR_IN_OUT' in in_out variable(s) declaration."); yyerrok;}
| VAR_IN_OUT var_declaration_list error END_OF_INPUT
	{$$ = NULL; print_err_msg(locf(@1), locl(@1), "unclosed in_out variable(s) declaration."); yyerrok;}
| VAR_IN_OUT error END_VAR
	{$$ = NULL; print_err_msg(locf(@2), locl(@2), "unknown error in in_out variable(s) declaration."); yyerrok;}
/* ERROR_CHECK_END */
;
```

這表明 `var_declaration` 用於 `VAR_IN_OUT ... END_VAR` 區塊中宣告輸入/輸出變數。

## 結論

`var_declaration` 在 iec_bison.yy 中是描述 IEC 61131-3 語言中變數宣告語法的非終端符號。它可以表示多種形式的變數宣告，包括基本變數、陣列、結構體和功能區塊等。語法規則描述了這些宣告的結構（變數名、冒號、類型等），同時也定義了如何處理各種錯誤情況。這些規則共同構成了 IEC 61131-3 語言中變數宣告的解析器部分。

當剖析器遇到相符的語法模式時，會執行對應的語意動作，通常是創建抽象語法樹 (AST) 節點，這些節點將在編譯器的後續階段中用於程式碼生成或其他分析。

找到 2 種授權類型的類似代碼