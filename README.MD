# OurC & OurScheme interpreter

完整的 OurC 和 OurScheme 直譯器程式，已經完全通過 Project 4，僅做為紀錄之用

請勿下載程式在提交系統上測試，不管改了多少內容

Notes : 有部分 spec 內容和實際測資有出入，要自己去注意到

## 快速開始

兩個直譯器各自是一個 `.cpp` 檔，用 g++ 直接編譯即可（以 g++ 13 測試過）。在 repo 根目錄執行：

```bash
# OurC
g++ OurC/p4/p4.cpp -o ourc.exe
./ourc.exe < p4-12-1-input.txt

# OurScheme
g++ OurScheme/p4/p4.cpp -o ourscheme.exe
./ourscheme.exe < your-input.txt
```

`OurC/p1`～`p3`、`OurScheme/p1`～`p3` 是前三個 Project 各自的版本，一般使用直接用 p4 即可。

## 輸入格式

- **第一行是測資編號**（例如 `1`），程式會直接略過；少了這行，第一行程式碼會被吃掉。
- 第二行起是要執行的程式碼，可以用 `<` 從檔案導入，也可以直接執行後手動輸入。
- 結束：OurC 用 `Done();`，OurScheme 用 `(exit)`。

OurC 範例：

```text
1
int x ;
x = 5 ;
cout << x * 2 << "\n" ;
Done() ;
```

OurScheme 範例：

```text
1
(define x 3)
(+ x 4)
(exit)
```

`p4-12-1-input.txt` 是一份完整的 OurC 測資，涵蓋函式、陣列、字串與格式化輸出。

## OurC Features

- Variables (int, float, char, string, bool)
- Arrays
- Functions (including lexical scope, recursion, pass params by reference)
- Environments (support for nested scopes)
- Conditional statements (if, if-else)
- Loops (while, do-while)
- Standard input/output (cin, cout)
- Formatted output (see `p4-12-1-input.txt`)
- Error handling
- Debug mode（需把 `OurC/p4/p4.cpp` 開頭的 `DEBUG` 改成 `true` 再重新編譯）

## OurScheme Features

- Data types (number, symbol, string, boolean, nil, error-object)
- Lists and pairs (standard lists, dotted pairs)
- Functional forms (quote, begin, and, or, cond, if)
- Functions (user-defined procedures, lambda, recursive calls, lexical scope)
- Environments (support for nested local environments using let)
- Variable binding and mutation (define, set!)
- Primitives (cons, car, cdr, eqv?, equal?, string operations, arithmetic & relational operators)
- Standard input/output (read, write, display-string, newline, type conversions)
- Verbose mode (verbose, verbose? to control define and clean-environment feedback)
- Error handling & recovery (precise line/column lexing errors, runtime checks, no-return-value tracking)

## 已知限制

- 兩者都沒有尾遞迴優化，也沒有處理遞迴深度。
- OurC 沒有完整的陣列邊界檢查。

## Notes for Project 4 (p4 筆記)

這兩份直譯器完成於 114-2 學期，先做好 OurC 才做好 OurScheme。

- OurC 採用 Recursive Descent Parser，解析語意後直接執行（未建立 AST 或產生中間碼）。
- OurC 運算子的語意實作方向不對：應透過 `+=` 實作 `+`，目前是用 `+` 實作 `+=`。
- OurC 迴圈內重複生成大量 const 物件，佔據 heap 空間並拖慢執行效能（應改為使用 static const）。
- 後續製作的 OurScheme 完全採用 AST，架構相對完整，但也沒有做尾遞迴優化。
