## インデント

他言語と異なり、インデントの深さでブロックが決まることに注意。  
多くのライブラリで空白スペース4つとなっている。  
決まりはなく、プロジェクト内で統一されていれば良い。

## コメントアウト

行中 `#` 以降はコメント扱いになる。

## for~in

要素数だけ繰り返す処理。

```python
for item in items:
    print(item.value)
```

## List => String

```python
print(list)
# ['A', 'B', 'C']

print(" ".join(list))
# [A B C]
```
## try-except

try-catchに該当する構文。  
`except` は`try`の中で例外が起きた場合に、  
`else` は`try`の中で例外が起きなかった場合に実行される。  

`except (例外クラス) as (変数名):` で、例外の内容を捕捉できる。

### 例

```python
try:
    value1 = 0
    value2 = 1
    
    print(value2 / value1)
except Exception as e:
    print(e)
else:
    print("No Error!")
finally:
    print("Done!")
```

### 出力例

```
division by zero
Done!
```