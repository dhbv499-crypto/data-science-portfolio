---
layout: portfolio
title: Data Science Portfolio | dhbv499-crypto
---

CISC7204 · Class L · dhbv499-crypto

# Data Science Portfolio

I use Python to explore probability questions from everyday life. For this project, I asked how a class of just 23 students can have a better than even chance of a shared birthday.

**Skills**　Probability modeling, Monte Carlo simulation, data visualization in Python.

## Who shares a birthday?

**Project status**　Analysis complete. [Explore the code, data and reproduction instructions](https://github.com/dhbv499-crypto/data-science-project).

### Why does 23 mark the halfway point?

![Probability of a birthday match for any pair and for a particular student, across classes of 2 to 60 students](figures/probabilities.svg)

Assume independent birthdays spread evenly across 365 days. In a class of 22, the probability that at least two people share a birthday is 47.57%. A 23rd student raises it to **50.73%**. There are 253 possible pairs in that class. A student asking whether anyone shares their own birthday has just 22 classmates to compare with, giving a probability of **5.86%**.

### What would we see in 100 classes?

![Distribution of the number of classes with a shared birthday in 200 batches of 100 classes](figures/sampling.svg)

Of 20,000 simulated classes, 10,206 had at least one birthday match (**51.03%**). Within individual batches of 100 classes, the count ranged from 40 to 63. A single survey can therefore differ from the theoretical percentage by several points.

### Would real classes follow the same pattern?

The model ignores leap days and seasonal variation in births. I would next repeat the simulation using observed daily birth frequencies to see whether the threshold moves.
