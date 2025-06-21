# 📚 排序算法详解（Sorting Algorithms Explained）

---

## 🧾 排序算法分类

| 分类       | 算法                     |
|------------|--------------------------|
| **交换类** | 冒泡排序、快速排序        |
| **插入类** | 插入排序、希尔排序        |
| **选择类** | 选择排序、堆排序          |
| **归并类** | 归并排序                  |
| **线性排序** | 计数排序、桶排序、基数排序 |

---

## 📌 各种排序算法详解

### 1️⃣ 冒泡排序（Bubble Sort）

> 每次比较相邻两个元素，较大的交换到右边，如气泡上浮。

```csharp
void BubbleSort(int[] arr) {
    for (int i = 0; i < arr.Length - 1; i++) {
        for (int j = 0; j < arr.Length - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                (arr[j], arr[j + 1]) = (arr[j + 1], arr[j]);
            }
        }
    }
}
```

- 时间复杂度：`O(n^2)`
- 空间复杂度：`O(1)`
- 稳定性：✅ 稳定
- 适用场景：小规模、近乎有序数据

---

### 2️⃣ 插入排序（Insertion Sort）

> 将一个数据插入到已排序序列中，形成新的有序序列。

```csharp
void InsertionSort(int[] arr) {
    for (int i = 1; i < arr.Length; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

- 时间复杂度：`O(n^2)`
- 空间复杂度：`O(1)`
- 稳定性：✅ 稳定
- 适用场景：数据基本有序、小规模数组

---

### 3️⃣ 选择排序（Selection Sort）

> 每次选出最小（最大）值放到前面，类似选班干部。

```csharp
void SelectionSort(int[] arr) {
    for (int i = 0; i < arr.Length - 1; i++) {
        int minIndex = i;
        for (int j = i + 1; j < arr.Length; j++) {
            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }
        (arr[i], arr[minIndex]) = (arr[minIndex], arr[i]);
    }
}
```

- 时间复杂度：`O(n^2)`
- 空间复杂度：`O(1)`
- 稳定性：❌ 不稳定
- 适用场景：内存小、稳定性不要求

---

### 4️⃣ 快速排序（Quick Sort）

> 分治法，将数组分成左右两部分，分别递归排序。

```csharp
void QuickSort(int[] arr, int low, int high) {
    if (low >= high) return;
    int pivot = arr[low];
    int left = low, right = high;
    while (left < right) {
        while (left < right && arr[right] >= pivot) right--;
        arr[left] = arr[right];
        while (left < right && arr[left] <= pivot) left++;
        arr[right] = arr[left];
    }
    arr[left] = pivot;
    QuickSort(arr, low, left - 1);
    QuickSort(arr, left + 1, high);
}
```

- 时间复杂度：平均 `O(n log n)`，最坏 `O(n^2)`
- 空间复杂度：`O(log n)`
- 稳定性：❌ 不稳定
- 适用场景：大数据、高性能排序（实际最常用）

---

### 5️⃣ 归并排序（Merge Sort）

> 分治法，将数组拆分成小段排序后再合并。

```csharp
void MergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = (left + right) / 2;
    MergeSort(arr, left, mid);
    MergeSort(arr, mid + 1, right);
    Merge(arr, left, mid, right);
}

void Merge(int[] arr, int left, int mid, int right) {
    int[] temp = new int[right - left + 1];
    int i = left, j = mid + 1, k = 0;
    while (i <= mid && j <= right) {
        temp[k++] = arr[i] <= arr[j] ? arr[i++] : arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    for (int m = 0; m < temp.Length; m++) arr[left + m] = temp[m];
}
```

- 时间复杂度：`O(n log n)`
- 空间复杂度：`O(n)`
- 稳定性：✅ 稳定
- 适用场景：链表排序、大规模数据外部排序

---

### 6️⃣ 堆排序（Heap Sort）

> 基于堆这种数据结构的选择排序，优先队列原理。

```csharp
void HeapSort(int[] arr) {
    int n = arr.Length;

    // 构建大顶堆
    for (int i = n / 2 - 1; i >= 0; i--)
        Heapify(arr, n, i);

    // 依次取出堆顶
    for (int i = n - 1; i >= 0; i--) {
        (arr[0], arr[i]) = (arr[i], arr[0]);
        Heapify(arr, i, 0);
    }
}

void Heapify(int[] arr, int n, int i) {
    int largest = i;
    int l = 2 * i + 1, r = 2 * i + 2;
    if (l < n && arr[l] > arr[largest]) largest = l;
    if (r < n && arr[r] > arr[largest]) largest = r;
    if (largest != i) {
        (arr[i], arr[largest]) = (arr[largest], arr[i]);
        Heapify(arr, n, largest);
    }
}
```

- 时间复杂度：`O(n log n)`
- 空间复杂度：`O(1)`
- 稳定性：❌ 不稳定
- 适用场景：不要求稳定的大数据排序

---

### 7️⃣ 计数排序（Counting Sort）

> 适用于整数集合，通过计数统计替代比较。

```csharp
void CountingSort(int[] arr) {
    int max = arr.Max();
    int[] count = new int[max + 1];

    foreach (int num in arr)
        count[num]++;

    int index = 0;
    for (int i = 0; i < count.Length; i++) {
        while (count[i]-- > 0) {
            arr[index++] = i;
        }
    }
}
```

- 时间复杂度：`O(n + k)` （k 为值域范围）
- 空间复杂度：`O(k)`
- 稳定性：✅ 稳定
- 适用场景：整数值域小，性能极高（如考试分数）

---

## 📊 对比表

| 排序算法     | 平均时间 | 空间复杂度 | 稳定性 | 特点/适用场景               |
|--------------|-----------|--------------|--------|-----------------------------|
| 冒泡排序     | O(n²)     | O(1)         | ✅ 稳定 | 简单但慢                     |
| 插入排序     | O(n²)     | O(1)         | ✅ 稳定 | 小规模、近似有序数据         |
| 选择排序     | O(n²)     | O(1)         | ❌ 不稳定 | 简单、无额外空间             |
| 快速排序     | O(n log n)| O(log n)     | ❌ 不稳定 | 快速、常用、性能极好         |
| 归并排序     | O(n log n)| O(n)         | ✅ 稳定 | 链表、外部排序               |
| 堆排序       | O(n log n)| O(1)         | ❌ 不稳定 | 无额外空间、结构复杂         |
| 计数排序     | O(n + k)  | O(k)         | ✅ 稳定 | 整数值域小，极快             |

---

## 🧠 总结

- ✅ 日常使用：**快速排序** 是绝大多数情况的首选；
- ✅ 数据近似有序：**插入排序** 性能极佳；
- ✅ 高稳定性需求：用 **归并排序**；
- ✅ 整数值域小：**计数排序** > 任何比较排序；
- ✅ 需要节省空间：**堆排序** 不用额外数组；
- ✅ 入门教学：先学 **冒泡/插入/选择** 理解基础原理。

---
