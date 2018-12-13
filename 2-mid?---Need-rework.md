```
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    
        int currSum = l1.val + l2.val;
        int remainder = currSum/10 ;
        int currDig = currSum%10;
        ListNode sum = new ListNode(currDig);
        l1 = l1.next;
        l2 = l2.next;
        ListNode currNode = sum;
        while (l1 != null && l2 != null) {
            currSum = l1.val + l2.val + remainder;            
            remainder = currSum /10;
            currDig = currSum%10;
            ListNode newDig = new ListNode(currDig);
            currNode.next = newDig;
            currNode = newDig;
            l1 = l1.next;
            l2 = l2.next;
        }
        if (remainder > 0) {
            while (l1 != null) { 
                currSum = l1.val + remainder;
                remainder = currSum /10;
                currDig = currSum%10;
                ListNode newDig = new ListNode(currDig);
                currNode.next = newDig;
                currNode = newDig;
                l1 = l1.next;
            } 
            while (l2 != null) { 
                currSum = l2.val + remainder;
                remainder = currSum /10;
                currDig = currSum%10;
                ListNode newDig = new ListNode(currDig);
                currNode.next = newDig;
                currNode = newDig;
                l2 = l2.next;
               
            } 
            
            if (remainder > 0 ) {
                currNode.next = new ListNode(remainder);
            }
        }
        if (l2 == null && l1 != null) {
            currNode.next = l1;
        }
        if (l1 == null && l2 != null) {
            currNode.next = l2;
        }
        return sum;    
    }
}
```