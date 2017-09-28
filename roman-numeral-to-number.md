```java
public class Solution {
    public int romanToInt(String s) {
        HashMap<Character, Integer> map = new HashMap<>();
        map.put('I',1);
        map.put('V',5);
        map.put('X',10);
        map.put('L',50);
        map.put('C',100);
        map.put('D',500);
        map.put('M',1000);
        int prev = 0, res=0;
        
        for(int i=s.length()-1; i>=0; i--){
                int cur = map.get(s.charAt(i));
                if(cur>=prev){
                    res+=cur;
                }else{
                    res-=cur;
                }
                prev = cur;
        }
        
        return res;
        
    }
}
```

- Integer to Roman
```java
public class Solution {
    public String intToRoman(int num) {
        int[] values = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
        String[] roman = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};
        StringBuilder res = new StringBuilder();
       for(int i=0; i<values.length;i++){
           while(num>=values[i]){
               num = num-values[i];
               res.append(roman[i]);
           }
       }
        
        return res.toString();
    }
}
```