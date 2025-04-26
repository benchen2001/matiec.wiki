根據你提供的 iec_bison.yy 內容，`VAR_GLOBAL ... END_VAR` 的語法展開如下：

---

### 1. 主規則

```yacc
global_var_declarations:
| VAR_GLOBAL CONSTANT global_var_decl_list END_VAR
    {$$ = new global_var_declarations_c(new constant_option_c(locloc(@2)), $3, locloc(@$));}
| VAR_GLOBAL RETAIN global_var_decl_list END_VAR
    {$$ = new global_var_declarations_c(new retain_option_c(locloc(@2)), $3, locloc(@$));}
/* ...錯誤檢查... */
```
這表示 `VAR_GLOBAL` 區塊可以有 `CONSTANT` 或 `RETAIN` 修飾，然後是一連串的變數宣告，最後以 `END_VAR` 結束。

---

### 2. 變數清單展開

```yacc
global_var_decl_list:
| global_var_decl_list global_var_decl ';'
    {$$ = $1; $$->add_element($2);}
```
這代表可以有多個變數宣告，每個宣告後面要有分號。

---

### 3. 單一變數宣告

```yacc
global_var_decl:
| global_var_spec ':' function_block_type_name
    {$$ = new global_var_decl_c($1, new fb_spec_init_c($3, NULL, locloc(@3)), locloc(@$));}
/* ...錯誤檢查... */
```
`global_var_spec` 代表變數名稱（或位置），`function_block_type_name` 代表型別。

---

### 4. global_var_spec 展開

```yacc
global_var_spec:
  global_var_list
| location
    {$$ = new global_var_spec_c(NULL, $1, locloc(@$));}
| global_var_name location
```
`global_var_list` 可以是多個變數名稱，`location` 則是位址（如 AT %QX0.0）。

---

### 5. 變數型別

```yacc
located_var_spec_init:
  simple_spec_init
| subrange_spec_init
| enumerated_spec_init
| array_spec_init
| initialized_structure
| single_byte_string_spec
| double_byte_string_spec
| ref_spec_init
```
這裡支援多種型別，包括基本型別、陣列、結構、字串、參考型別等。

---

### 6. 範例

```iec
VAR_GLOBAL
    gEnable : BOOL := TRUE;
    gCount  : INT := 0;
END_VAR
```
展開流程：
- `VAR_GLOBAL global_var_decl_list END_VAR`
- `global_var_decl_list` 由多個 `global_var_decl` 組成
- 每個 `global_var_decl` 會展開為 `global_var_spec ':' 型別`

---

### 7. 小結

`VAR_GLOBAL ... END_VAR` 在 iec_bison.yy 的展開結構如下：

```
global_var_declarations
  └── VAR_GLOBAL [CONSTANT|RETAIN] global_var_decl_list END_VAR
         └── global_var_decl_list
                └── global_var_decl ';'
                        └── global_var_spec ':' 型別
```

這樣的設計讓全域變數宣告能支援多型別、多變數、常數/保留屬性等功能。

找到 1 種授權類型的類似代碼