```
class Solution {
    public boolean isLongPressedName(String name, String typed) {
        if (name.length() > typed.length())
            return false;
        int j = 0; 
        for (int i = 0 ; i < name.length(); i++ ){
            
            if (j == typed.length() && i < name.length() ) {
                    return false;
                }
            
            if (name.charAt(i) != typed.charAt(j)) {
                while (j > 0 && j < typed.length() && typed.charAt(j) == typed.charAt(j-1)) {
                    j++;
                }
                if (j == typed.length() && i < name.length() ) {
                    return false;
                }
                if (name.charAt(i) != typed.charAt(j)) {
                    return false;
                }
            } 
            j++;
        }
        while (j < typed.length() - 1) {
            if (typed.charAt(j) != typed.charAt(j+1)) {
                return false;
            }
            j++;
        }
        return true;
    }
}
```
