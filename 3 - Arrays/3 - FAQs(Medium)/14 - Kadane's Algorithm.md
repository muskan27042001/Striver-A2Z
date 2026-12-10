# 🟡 Kadane's algorithm

### Brute
```cpp
int maxSubArray(vector<int>& arr) {
  int n = arr.size();
  int maxi = INT_MIN;
  for(int i=0;i<n;i++){
    for(int j=i;j<n;j++){
      int sum = 0;
      for(int k=i;k<=j;k++){
        sum += arr[k];
      }
      maxi = max(maxi , sum);
    }
  }
  return maxi;
}
```
```
TC = O(N^N^N)
SC = O(1)
```

---

### Better
```cpp
int maxSubArray(vector<int>& arr) {
  int n = arr.size();
  int maxi = INT_MIN;
  for(int i=0;i<n;i++){
    int sum = 0;
    for(int j=i;j<n;j++){
      sum += arr[j];
      maxi = max(maxi , sum);
    }
  }
  return maxi;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Optimal
```cpp
int maxSubArray(vector<int>& nums) {
  int n = nums.size();
  int sum = 0;
  int maxi = INT_MIN;
  for(int i=0;i<n;i++){
    sum += nums[i];
    maxi = max(maxi, sum);
    if(sum < 0){
      sum = 0;
    }
  }
  return maxi;
}
```
```    
TC = O(N)
SC = O(1)
```
```
[ -2 , 1 , -3 , 4 , -1 , 2 , 1 , -5 , 4 ]
                --------------
i = 0 (-2) , sum = -2 , maxi = -2 , sum = 0
i = 1 (1) , sum = 1 , maxi = 1
i = 2 (-3) , sum = -2 , maxi = 1 , sum = 0
i = 3 (4) , sum = 4 , maxi = 4 
i = 4 (-1) , sum = 3 , maxi = 4
i = 5 (2)  , sum = 5 , maxi = 5
i = 6 (1) , sum = 6 , maxi = 6
i = 7 (-5) , sum = 1 , maxi = 6
i = 8 (4) , sum = 5 , maxi = 6
```
