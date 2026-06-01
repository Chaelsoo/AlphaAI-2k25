# AI-Based Task Scheduling Problem (AITSP)

> Can your AI find the fastest way to get all tasks done?

[Kaggle competition](https://www.kaggle.com/competitions/ai-based-task-scheduling-problem-aitsp)

## What's the problem?

This is a Flow Shop Scheduling Problem. You have N jobs and M machines. Every job must go through all machines in the same fixed order. The goal is to find the ordering of jobs that minimizes the **makespan**, which is the total time from start to finish.

If you have 10 jobs and 5 machines, you need to find the best permutation of those 10 jobs. The problem is there are 10! (3.6 million) possible orderings, and you can't just brute force it, especially when the instances go up to 100 jobs x 20 machines.

## How makespan is computed

```python
completion_time[i][j] = max(
    completion_time[i-1][j],   # wait for same machine to free up
    completion_time[i][j-1]    # wait for previous machine to finish on this job
) + processing_time[job][machine]
```

The answer is `completion_time[last_job][last_machine]`.

## My approach

I built a hybrid meta-heuristic scheduler that runs multiple algorithms in sequence and keeps the global best.

### NEH Heuristic (the starting point)
NEH (Nawaz-Enscore-Ham) is a classic greedy constructive heuristic. It sorts jobs by total processing time in descending order, then inserts each job one by one at whatever position gives the lowest makespan. Fast and produces a solid starting solution.

### Iterated Greedy (the main workhorse)
IG is empirically one of the best algorithms for flow shop scheduling. Each iteration:
- **Destruction**: remove `d` random jobs from the current solution
- **Construction**: reinsert them one by one at their best positions (same logic as NEH)
- **Acceptance**: keep it if it's better, or accept worse solutions with some probability (simulated annealing style)

### Artificial Bee Colony (ABC)
Inspired by how bees search for food. Three types of bees work together:
- **Employed bees** explore around known food sources using swap/insert/reverse moves
- **Onlooker bees** prefer better food sources via fitness-proportional selection
- **Scout bees** abandon exhausted sources and explore new random ones

### Harmony Search (HS)
Inspired by musicians improvising. Maintains a memory of good solutions and generates new ones by combining existing harmonies with some random variation.

### The hybrid pipeline
NEH runs first to get a good starting point. Then IG, ABC, and HS each run in sequence. The global best is tracked across all of them. Final step is another IG pass to squeeze out a bit more.

## Instances

24 instances total, ranging from 10x5 to 100x20 (jobs x machines).
