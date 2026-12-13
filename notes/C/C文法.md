## 配列
* 式の中では、配列はその先頭要素へのポインタに読み替えられる
  * 添字演算子`[]`の有無に関わらず！

## 文字列リテラル
* char型の配列
 →char型の配列は、式の中ではcharへのポインタに読み替えられる
* 関数と同じく書き込み禁止領域に置かれる
***

## ポインタ
### 基本
* ポインタのインクリメント
  * ポインタにn加算→ポインタの指す型のサイズ × n だけ進む

### 関数ポインタ
#### 関数ポインタの宣言
#### ★解読が難しい例
* 例1）
```c
/* signal(2)の宣言 */
void (*signal(int sig, void (*func)(int)))(int); /* ① */
```
読み方
```c
x = signal(int sig, void (*func)(int)) /* ② */
```
と置くと、①は以下に読み替えられる
```c
void (*x)(int); /* ③ */
```
②、③から
`ｘは、「戻り値void, 引数intの関数」へのポインタ`とわかる

そして②より、
`xはint sig, void (*func)(int)を引数にとる`ので、
まとめると、
```text
signalは
　・引数：int sig, void (*func)(int)
　・戻り値：「戻り値void, 引数intの関数」へのポインタ
の関数
```
 であるとわかる

***

## const修飾子
* 型を修飾し、読み出し専用であることを意味する
* 例
```c
char const *src
const char *src
```
意味：srcは＜読み出し専用のchar＞へのポインタである
(src is pointer to read-only char)

```c
char * const src
```
意味：srcはcharへの読み出し専用のポインタである
(src is read-only pointer to char)


## typedef
* 関数ポインタに名前をつける
( `signal(2)` の例 )
```c
typedef void (*sighandler_t)(int);
```
**引数: int, 戻り値: voidの関数へのポインタ型** (つまり `void (*)(int)`)に、
**`sighandler_t`** という名前をつけている

## マクロ(プリプロセッサ)
### 可変引数 `(...)`, `__VA_ARGS__`<br>

```c
#define LOG(fmt, ...) printf(fmt, ##__VA_ARGS__)

/* 以下のいずれもLOG(fmt, ...)のマクロが効く */
LOG("value is %d", 123);
LOG("error occurred\n");
```
※`##__VA_ARGS__`は可変引数が空の時にカンマ `,` を削除してくれる
***
### トークン連結演算子 `##`
`##`は左右のトークンを結合して新しいトークンを作る<br>
```c
#define MAKE_VAR(name) var_##name

/* 展開前(マクロで記述) */
MAKE_VAR(test)
/*  展開後 */
var_test
```

### 定義済みマクロ


## 参考
https://gihyo.jp/book/2017/978-4-7741-9381-6
