# 第５回　Google Mapsはすごい（経路最適化）

## コードの目的
- N個のノードを順に全て時の最短のルートを発見し、その距離を出力する

## アルゴリズム
### 次に辿るべきノードを見つけ、全てのノードを回るまで見つける
`def solve(cities:list) -> list:`  
たどったノードは、訪れたノードを記録するvisitedと、最終的にたどったパスを記録するtourに追加する。

### visitedにないノードの中で、今いるノードから一番近いノードを見つける
`def near_node(current:int, cities:list, visited:set) -> int:`
- distanceから2点間の距離を求め、最短のものを見つける。
```python
for i in range(len(cities)):
    if i not in visited:
        to_i_distance = distance(cities,current,i)
        if to_i_distance < short_distance:
            short_distance = to_i_distance
            nearest_node = i
 ```

### 2点間の距離を求める
`def distance(cities:list,node1:int,node2:int) -> float:`
- 二点間の距離はこのように計算する
`distance = ((x1 - x2)**2 + (y1 - y2)**2) ** 0.5`

### 2-opt
`def two_opt(tour:list,cities:list) -> list:`
- 一度完成したtourに対して、エッジを一つ取り出し、比較したいエッジを取り出す。
```python
# 2つのエッジの現在の距離の合計を計算
old_distance = distance(cities,current1,next1) + distance(cities,current2,next2)
# 4つの点を組み替えた時の距離の合計を計算
new_distance = distance(cities,current1,current2) + distance(cities,next1,next2)
```
- もし新たな距離の方が良ければ変更する。
  - tokenの発行部分を整理したり、事前に計算してtokenを書き換える部分を別の関数に書き換えることで、より綺麗になるかもしれない。
- 括弧の中身を計算する部分を関数にすることで、abs,int,roundの処理で重複してコードを書くことを防いだ。
