
**Segment Tree**

배열이 주어져 있을 때 배열의 임의의 인덱스 l <= r에 대해 [l, r]의 합을 구해야한다고 하자.
이 경우 Naive한 방법으로는 단순히 범위에 대해 합을 구할 수 있다.
또는 index-0을 기준으로 해당 index-i까지의 합만을 저장해놓고 Sum[r] - Sum[l]을 통해 O(1)을 시간으로 합을 구할 수 있다.(부분합)
여기에서 문제가 더 까다로워져서 배열의 원소가 실시간으로 바뀌는 경우 Segment Tree가 구원자의 역할을 할 수 있다.



**시간복잡도**

하나의 숫자를 변경해 수를 더하는 경우에서 
Update : O(lgN)
Search : O(lgN)
M번 수행한 경우 (MlgN) (일반적인 덧셈의 경우 O(M+MN) )






**메모리 (배열의 크기)**

트리는 2^k가 N을 넘는 최소한의 k를 구한다.
int h = (int)ceil(log2(n));
int tree_size = (1 << (h+1));
이 2^(k+1)이 트리사이즈 = 32

이 과정이 귀찮으면 N*4로 사용하여도 된다.

![](http://cfile23.uf.tistory.com/image/256DB33B58BF06FB1DAC74)

N=12인 경우 위와 같은 트리가 만들어지게 된다.


**세그먼트 트리 만들기**


1. 초기화

`template Tree[tree_size]`

`tempalte arr[N]`

`template init(Node, left, right){`

     `if left==right`

          `Tree[Node]=arr[left]`

      `mid = (left+right)/2`

     `return Tree[Node]=init(Node, left, mid)+init(Node, mid+1, right)`
 `}`



2. 수정
void update(int node, int left, int end, int index, template diff)

{

    if (left>index || right < index)

        return;

    
    Tree[node] += diff;

 
    if(left != right)

    {

        int mid = (start + end) / 2;

        update(node * 2, left, mid, index, diff);

        update(node * 2 + 1, mid + 1, right, index, diff);

    }
 