# 🟢 02 - Remove duplicates from sorted array

### Brute
```cpp
int removeDuplicates(vector<int>& nums) {
  int n = nums.size();
  if(n == 0){
    return 0;
  }
  vector<int> temp;
  for(int num : nums){
    bool alreadyPresent = false;
    for(int value : temp){
      if(value == num){
        alreadyPresent = true;
        break;
      }
    }
    if(!alreadyPresent){
      temp.push_back(num);
    }
  }
  for(int i=0;i<temp.size();i++){
    nums[i] = temp[i];
  }
  return temp.size();
}
```
```
TC = O(N^N)
SC = O(N)
```

---

### Better
```cpp 
int removeDuplicates(vector<int>& nums) {
  int n = nums.size();
  if(n == 0){
    return 0;
  }
  vector<int> temp;
  temp.push_back(nums[0]);
  for(int i=1;i<n;i++){
    if(nums[i] != nums[i-1]){
      temp.push_back(nums[i]);
    }
  }
  for(int i=0;i<temp.size();i++){
    nums[i] = temp[i];
  }
  return temp.size();
}
```
```
TC = O(N)
SC = O(N)
```

---

### Optimal
```cpp
int removeDuplicates(vector<int>& nums) {
  int i = 0;
  int n = nums.size();
  for(int j = i+1;j<n;j++){
    if(nums[i] != nums[j]){
      nums[i+1] = nums[j];
      i++;
    }
  }
  return i+1;
}
```
```
TC = O(N)
SC = O(1)
```
```
1  1  2  2  2  3  3  
0  1  2  3  4  5  6 : index

i = 0 , j = 1 , 1 == 1, same
i = 0 , j = 2 , 1 !=2 , not same , i++
  
1  2  2  2  2  3  3  
0  1  2  3  4  5  6 : index

i = 1 , j = 3 , 2 == 2, same 
i = 1 , j = 4 , 2 == 2 , same
i = 1 , j = 5 , 2 != 3 , not same , i++

1  2  3  2  2  3  3  
0  1  2  3  4  5  6 : index

i = 2 , j = 6 , 3 == 3 , same
```
