# 🟡 04 - Union of 2 sorted arrays

### Optimal
```cpp
vector<int> unionArray(vector<int>& nums1, vector<int>& nums2) {
  vector<int> ans;
  int n1 = nums1.size();
  int n2 = nums2.size();
  int i = 0;
  int j = 0;
  while(i < n1 && j < n2){
    if(nums1[i] <= nums2[j]){
      if(ans.size() == 0 || ans.back() != nums1[i]){
        ans.push_back(nums1[i]);
      }
      i++;
    }
    else{
      if(ans.size() == 0 || ans.back() != nums2[j]){
        ans.push_back(nums2[j]);
      }
      j++;
    }
  }
  while(i < n1){
    if(ans.size() == 0 || ans.back() != nums1[i]){
      ans.push_back(nums1[i]);
    }
    i++;
  }
  while(j < n2){
    if(ans.size() == 0 || ans.back() != nums2[j]){
      ans.push_back(nums2[j]);
    }
    j++;
  }
  return ans;
}
```
```
TC = O(N1 + N2)
SC = O(N1 + N2)
```
```
  [  1  1  2  3  4  5  ]
     i

  [  2  3  4  4  5  6  ]
     j

ans = 1


  [  1  1  2  3  4  5  ]
        i

  [  2  3  4  4  5  6  ]
     j

ans = 1


  [  1  1  2  3  4  5  ]
           i

  [  2  3  4  4  5  6  ]
     j

ans = 1 , 2 


  [  1  1  2  3  4  5  ]
              i

  [  2  3  4  4  5  6  ]
     j

ans = 1 , 2 , 3


  [  1  1  2  3  4  5  ]
              i

  [  2  3  4  4  5  6  ]
        j

ans = 1 , 2 , 3


  [  1  1  2  3  4  5  ]
                 i

  [  2  3  4  4  5  6  ]
        j

ans = 1 , 2 , 3 


  [  1  1  2  3  4  5  ]
                 i

  [  2  3  4  4  5  6  ]
           j

ans = 1 , 2 , 3 , 4


  [  1  1  2  3  4  5  ]
                    i

  [  2  3  4  4  5  6  ]
           j

ans = 1 , 2 , 3 , 4


  [  1  1  2  3  4  5  ]
                    i

  [  2  3  4  4  5  6  ]
              j

ans = 1 , 2 , 3 , 4


  [  1  1  2  3  4  5  ]
                    i

  [  2  3  4  4  5  6  ]
                 j

ans = 1 , 2 , 3 , 4 , 5


  [  1  1  2  3  4  5  ]
                          i

  [  2  3  4  4  5  6  ]
                 j

ans = 1 , 2 , 3 , 4 , 5



  [  1  1  2  3  4  5  ]
                          i

  [  2  3  4  4  5  6  ]
                    j

ans = 1 , 2 , 3 , 4 , 5 , 6


  [  1  1  2  3  4  5  ]
                          i

  [  2  3  4  4  5  6  ]
                          j

ans = 1 , 2 , 3 , 4 , 5 , 6
```
