# Bubble Sort

氣泡排序法的 Python 實現

## 算法說明

氣泡排序法 (Bubble Sort) 是一種簡單的排序算法，通過重複交換相鄰元素的位置來將最大的元素逐步"冒泡"到序列末端。

## 時間複雜度

- 最差: O(n²)
- 平均: O(n²)
- 最佳: O(n)

## 空間複雜度

O(1)

## 特性

- 穩定排序
- 原地排序

## 使用方法

```python
from bubble_sort import bubble_sort

data = [64, 34, 25, 12, 22, 11, 90]
sorted_data = bubble_sort(data)
print(sorted_data)  # [11, 12, 22, 25, 34, 64, 90]
```

## 運行測試

```bash
python bubble_sort.py
```