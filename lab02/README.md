
1.1 Question. Why do we keep the fastest run instead of the average of all runs?

We keep the fastest run because other programs can slow the code down. The fastest time is the closest to how fast the code really is.


3.3 Questions 
1. When n doubles, by how much does each count grow? Write the pattern for each function.
   
When n doubles, constant stays the same and log only goes up by 1. Linear doubles, n log n is a little more than double, and quadratic is about 4 times bigger.


2. Check quadratic_ops against the lecture formula n(n-1)/2 for n = 1,000. Do they match?
   
Yes, they match. Both give 499,500 when n is 1,000.


3. Were your predictions in 3.1 correct? Which one surprised you, if any?
   
Yes, My predictions in 3.1 are correct.

4.2 Questions 
1. Which functions match the table above most closely? Which ratios are "noisy"?
   
Quadratic matched best, with 4.14 and 4.18, and linear was close at first with 2.21 and 2.37. n log n was the noisiest at 0.88, 2.85 and1.25, and linear 1.05 and quadratic 2.21 were also off. Constant and log stayed around 1.



2. Why are the ratios for constant_ops and log_ops so unreliable? (Hint: how long do they take?)

They finish so fast that even a very small delay can change the ratio a lot.

3. Using the quadratic ratio, predict how long quadratic_ops would take for n = 16,000. Then run it and compare. (time_it runs it 5 times, so this cell can take about 20 seconds or more. Let it finish.)

I predicted about 6 seconds and got 7.28 seconds.


5.1 Questions
1. On a log-log chart, the lines for n and n² are straight but have different slopes. Which line is steeper, and why does that make sense?
    
The n^2 line is steeper. When n doubles, n only doubles but n^2 becomes 4 times bigger, so its slope is 2 instead of 1.


2. Try removing the two scale lines (plt.xscale and plt.yscale). What happens to the small growth rates? Why do we use log scales?
   
The quadratic line takes up most of the chart, and the small ones look flat at the bottom. We use log scales so we can see all of them clearly.


6.3 Best case. Time all three on [7, 7] + list(range(100_000)). What happens, and why? 

All three return False almost right away because the duplicate is at the start. Version 2 is a bit slower because it copies the rest of the list before checking.



6.4 AI code review. Version 2 looks like it has only one loop. Using your ratios, what is its real Θ? Which part of the code hides the second loop? 

Version 2 is really Θ(n²). It looks like it has only one loop, but A[i] in A[i+1:] also goes through the list, so that is the hidden loop.


6.5 Trade-off. Version 3 is the fastest. What does it cost in memory, compared with Version 1?

Version 3 uses more memory because it stores the numbers in a set. Version 1 only uses Θ(1).


7.1 Question. Your average is probably close to, but not exactly, 500.5. Why?

The keys were picked randomly, so some came up more than others.



Reflection 
1. Which result today best matched what you learned in the lecture? Which one surprised you?
   
The quadratic count matched the lecture because it was exactly the same as the formula. What surprised me is that Version 2 was slow even though it looks like it only has one loop.


2. If you had to convince a classmate that Big-O matters in real life, which table or chart from today would you show them, and why?
   
I would show them the Part 6 times. All three give the same answer, but Version 3 is way faster, so how you write your code really matters.
