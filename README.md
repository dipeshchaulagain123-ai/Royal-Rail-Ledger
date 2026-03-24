# Royal Rail Ledger

## Summary
This project implements five functions that operate on singly and doubly linked lists representing cargo trains. The tasks include:
1. Building a singly linked list from a Python list.
2. Converting a singly linked list back to a list.
3. Finding the first repeated cargo code in a singly linked list.
4. Removing all nodes with a given value from a doubly linked list.
5. Checking if a doubly linked list is a palindrome (reads the same forward and backward).

## Approach
- **build_sll_from_list**: Iterates through the input list, creating nodes and linking them in order.
- **sll_to_list**: Traverses the linked list and collects values into a Python list.
- **find_first_repeat_sll**: Uses a set to track seen values; returns the first duplicate encountered.
- **remove_all_from_dll**: Traverses the doubly linked list, handling pointer updates for head/tail and adjacent nodes. A temporary `next_node` is stored before removal to avoid losing the rest of the list.
- **is_train_palindrome**: Uses two pointers (head and tail) moving inward, comparing values. Works for both even and odd lengths.

## Complexity
- **build_sll_from_list**: O(n) time, O(n) space.
- **sll_to_list**: O(n) time, O(n) space.
- **find_first_repeat_sll**: O(n) time, O(n) space (set).
- **remove_all_from_dll**: O(n) time, O(1) additional space.
- **is_train_palindrome**: O(n) time, O(1) space.

## Edge Cases Handled
- Empty lists (for all functions).
- Single-node lists.
- Repeated values, including consecutive duplicates.
- Removing from the head or tail.
- Removing all nodes (empty list after removal).
- Palindromes with even and odd lengths.

## Assistance & Sources
- No external libraries were used.
- The implementation is based on standard linked list operations and the assignment specifications.
- The class definitions were provided; only the functions were implemented.