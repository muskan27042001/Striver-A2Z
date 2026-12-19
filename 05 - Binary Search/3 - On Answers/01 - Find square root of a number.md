# 🟡 01 - Find square root of a number

### Brute
```cpp
int floorSqrt(int n) {
  int i = 1;
  while(1LL*i*i <= n){
    i++;
  }
  return i-1;
}
```
```
TC = O(N)
SC = O(1)
```

----

### Optimal
```cpp
int floorSqrt(int n)  {
  int l = 1;
  int h = n;
  int ans = 0;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(mid <= n/mid){  // mid*mid <= n
      ans = mid;
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return ans;
}
```
```
TC = O(logN)
SC = O(1)
```
```
n = 36
l = 1 , h = 36 , ans = 1

l = 1 , h = 36 
mid = 18
18*18 > n 
h = 17

l = 1 , h = 17
mid = 9
9*9 > n
h = 8

l = 1 , h = 7 
mid = 4
4*4 <= n
ans = 4
l = 5

l = 5 , h = 7
mid = 6
6*6 <= n
ans = 6
l = 7

l = 7 , h = 7
mid = 7
7*7 > n
h = 6

ans = 6
```
