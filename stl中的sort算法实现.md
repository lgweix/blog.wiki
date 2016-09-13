### 算法适用范围
STL所提供的各式各样的算法中，sort是最复杂最庞大的一个。这个算法接受两个RandomAccessIterators.STL的所有关系型容器都拥有自动排序的功能（底层结构用RB-tree），所以不需要用到sort算法。序列式容器中的stack,queue和priority-queue都有特别的出入口，不充许用户对元素排序。剩下的vector,deque,list,前两者的迭代器属于RandomAccesslterators,适合sort算法，list的迭代器则属于BidirectioinallIterators,都不适合sort算法，而要使用自带的member functions sort().

### sort算法的实现
stl的sort算法，数据量大时采用quick sort，分段递归排序。一旦分段后的数据量小于某个门槛，为避免quick sort的递归调用带来的函数调用额外负荷，就改用Insertion Sort。如果递归层次过深，还会改用Heap Sort。

### 为什么sort算法要求迭代器属于RandomAccessIterators
quick sort的时候，选取基准值很关键，最理想的方式是取整个序列的头、尾、中间三个位置元素的中值。这种算法叫做mediun-of-three-quicksort.为了能够快速取出中央位置，显然迭代器必须能够随机定位亦即必须是个RandomAccessIterators

### stl对quicksort的改良
不当的基准值选择会导致quicksort恶化为
```math
O(N^2)
```
stl采用一种叫Introspective Sorting(内省排序算法)，简称IntroSort,其行为大部分情况下与median-of-3 quick sort完全相同。但是当分割行为有恶化为二次行为的倾向时，能够自我侦测，转而改用heap sort,使效率维持在O（N log N)
