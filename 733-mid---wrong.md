Problem of this is that it is not ordered, based on the start index.
Time for this is O(n) + 26*26 n is set 500 this is not fast.
```
class Solution {
    public List<Integer> partitionLabels(String S) {
        Map <Character, List<Integer>> letterInterval = new HashMap<>();
        List<List<Integer>> intervals = new ArrayList<>();
        int totalLength = S.length();
        for (int i = 0 ; i < totalLength ; i++ ) {
            char currChar = S.charAt(i);
            if (! letterInterval.containsKey(currChar)) {
                letterInterval.put(currChar, new ArrayList<Integer>(2));
                letterInterval.get(currChar).add(0, i);
                letterInterval.get(currChar).add(1, i);
            } else {
                letterInterval.get(currChar).set(1, i);                    
            }
        }
        
        for (List<Integer> m : letterInterval.values()) {
            int start = m.get(0);
            int end = m.get(1);
            boolean used = false;
            for (int i = 0 ; i < intervals.size() ; i++) {
                List<Integer> interval = intervals.get(i);
               
                if (start < interval.get(0) && end > interval.get(0)) {
                    used = true;
                    interval.set(0, start);
                    if (end > interval.get(1)) {
                        interval.set(1, end);
                    }
                } else if (start > interval.get(0) && start <interval.get(1)) {
                    used = true;
                    if (end > interval.get(1)) {
                        interval.set(1, end);
                    }
                } 
            } if (!used) {
                intervals.add(Arrays.asList(start, end));
            }
        }
        List<Integer> result = new ArrayList<>();
        for (List<Integer> l : intervals) {
            result.add (l.get(1)- l.get(0)+1);
        }
        return result;
    }
}
```
