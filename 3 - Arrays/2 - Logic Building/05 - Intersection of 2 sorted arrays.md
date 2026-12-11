# 🟡 05 - Intersection of 2 sorted arrays

### Optimal
```cpp
vector<int> intersectionArray(vector<int>& nums1, vector<int>& nums2) {
  int n1 = nums1.size();
  int n2 = nums2.size();
  int i = 0;
  int j = 0;
  vector<int> ans;
  while(i < n1 && j < n2){
    if(nums1[i] < nums2[j]){
      i++;
    }
    else if(nums2[j] < nums1[i]){
      j++;
    }
    else{
      ans.push_back(nums1[i]);
      i++;
      j++;
    }
  }
  return ans;
}
```
```
TC = O(N1 + N2)
SC = O(N1 + N2)
```
```
[  1  2  2  3  3  4  5  6  ]
   i

[  2  3  3  5  6  6  7]
   j



[  1  2  2  3  3  4  5  6  ]
      i

[  2  3  3  5  6  6  7]
   j
ans = 2


[  1  2  2  3  3  4  5  6  ]
         i

[  2  3  3  5  6  6  7]
      j
ans = 2


[  1  2  2  3  3  4  5  6  ]
            i

[  2  3  3  5  6  6  7]
      j
ans = 2 , 3


[  1  2  2  3  3  4  5  6  ]
               i

[  2  3  3  5  6  6  7]
         j
ans = 2 , 3 , 3


[  1  2  2  3  3  4  5  6  ]
                  i

[  2  3  3  5  6  6  7]
            j
ans = 2 , 3 , 3


[  1  2  2  3  3  4  5  6  ]
                     i

[  2  3  3  5  6  6  7]
            j
ans = 2 , 3 , 3 , 5


[  1  2  2  3  3  4  5  6  ]
                        i

[  2  3  3  5  6  6  7]
               j
ans = 2 , 3 , 3 , 5 , 6


[  1  2  2  3  3  4  5  6  ]
                             i

[  2  3  3  5  6  6  7]
                  j
ans = 2 , 3 , 3 , 5 , 6
```
