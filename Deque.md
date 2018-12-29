```
import java.util.Iterator;
import java.util.LinkedList;

public class Deque<Item> implements Iterable<Item> {

    private Node head;
    private Node tail;
    private int size;

    private class Node{
        Node previous;
        Node next;
        Item item;
    }
    // construct an empty deque
    public Deque(){
        head = null;
        tail = head;
        size = 0;
    }

    // is the deque empty?
    public boolean isEmpty() {
        return head == null;
    }

    // return the number of items on the deque
    public int size(){
        return size;
    }

    // add the item to the front
    public void addFirst(Item item) {
        Node newfirst = new Node();
        newfirst.item = item;
        newfirst.previous = null;
        newfirst.next = head;
        head.previous = newfirst;
    }

    // add the item to the end
    public void addLast(Item item) {
        Node newlast = new Node();
        newlast.item = item;
        newlast.previous = tail;
        newlast.next = null;
        tail.next = newlast;

    }

    // remove and return the item from the front
    public Item removeFirst() {
        Item item = head.item;
        head = head.next;
        return item;
    }
    // remove and return the item from the end
    public Item removeLast() {
        Item item = tail.item;
        tail = tail.previous;
        return item;

    }
    // return an iterator over items in order from front to end
    public Iterator<Item> iterator() {
        return new DequeIterator();
    }

    // unit testing (optional)
    public static void main(String[] args){

    }

    private class DequeIterator implements Iterator<Item> {

        @Override
        public boolean hasNext() {
            return head == null;
        }

        @Override
        public Item next() {
            Item item = head.item;
            head = head.next;
            return item;
        }

        @Override
        public void remove(){
            /*not supported*/
        }
    }
}

```