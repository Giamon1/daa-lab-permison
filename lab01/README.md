
Part 4.2 Explain the bug. Which test failed, and why?

The test 2 failed. The function starts with max_val = 0, and all the numbers in [-5, -2, -9] are smaller than 0. So max_val never changes and the function returns 0, which isn't even in the list. Test 6 is also wrong because an empty list has no largest number, but the function just returns 0.

Part 5.4 Questions 
1. When n becomes 10 times bigger, what happens to the linear search count? What about binary search? 

Linear search also becomes 10 times bigger, because it may have to look at every item. Binary search only adds about 3 more checks, because every check cuts the list in half.

2. In the lecture, we said binary search needs about 20 checks for 1,000,000 names. Does your table agree? 

Yes, Binary search took exactly 20 checks for n = 1,000,000.

3. Binary search is much faster. Why can't we always use it?

Because it only works on sorted list. It looks at the middle item and throws away one half, and that only makes sense if the items are in order. If the list isn’t sorted, we have to use linear search, or sort it first.


Part 6.1 Questions 
1. Run it 3 times. Are the times exactly the same each run? Why or why not? 

No, they are close but a little different each time. The computer is also doing other things in the background, so the time changes from run to run.

2. Compare your times with a classmate's. Are they the same? What does this tell you about using a stopwatch to compare algorithms?

Our times were different, because our computers are different. So timing depends on the computer and not only on the algorithm. That is why a stopwatch isn’t a good way to compare algorithms.


Part 7 AI code review
1. Read it: can I explain every line? Yes, It sends the list to Python’s built-in max() and returns the result.

2. Check the properties: is every step clear? Does it always stop?  It’s short and clear, but the real work is hidden inside max(). It always stop because max() goes through the list once.

3. Try the edge cases from Part 4: which pass, which fail? Test 1 to 5 pass (9, -2, 5, 3,4). Test 6 gives an error because it has empty list.

4. Count the steps: about how many comparisons for n items? About n – 1 comparisons, the same as our FindMax.


Did the AI's code have any problems? If it used Python's built-in max(), explain what it does with an empty list.

It works for normal lists, including negative numbers, so it doesn’t have the bug that find max_v1 had. The only problem is the empty list. max() raises ValueError: max() iterable argument is empty. This is better than returning a wrong answer, but the messages is not clear as the one in part 4, and the AI’s code doesn’t handle that case.


Reflection 
1. Which part of today's lab was the hardest? What did you do when you got stuck?

The hardest part was Part 5. I had trouble understanding how low, high, and mid change after each check. When I got stuck, I re-read the lesson and used an AI tool to help me. I asked it to explain the parts I didn’t understand, and I ran the function on the small list in 5.2 to see which half was thrown away each time. After that, the counts in the table made sense to me.

2. In your own words, why do we count steps instead of only timing our programs?

We count steps instead of only timing our programs because timing changes depending on the computer and on what else is running, so two people get different numbers for the same code. Counting steps gives the same answer everywhere, and it shows how the work grows when the list gets bigger.

