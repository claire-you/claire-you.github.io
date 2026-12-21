---
layout: post
title: Calculating Planet Volumes Using NumPy
image: "/posts/planet-volumes-image.png"
tags: [Python, NumPy]
---

This project uses NumPy to calculate the volume of one sphere, then of eight, then of one million.

# Table of Contents

- [00. Project Overview](#project-overview)
- [01. Testing the Formula](#testing-the-formula)
- [02. The Planets](#the-planets)
- [03. Scaling Up](#scaling-up)
- [04. Learnings](#learnings)

___

# 00. Project Overview <a name="project-overview"></a>

The volume of a sphere is 4/3 × pi × r³. The goal is to apply this formula efficiently, whether there is one radius or a million.

___

# 01. Testing the Formula <a name="testing-the-formula"></a>

```python
import numpy as np

r = 10
volume = 4/3 * np.pi * r**3
print(volume)
```

Starting with one radius makes it easy to check the formula before applying it to more data. The result is about 4,188.79.

___

# 02. The Planets <a name="the-planets"></a>

```python
radii = np.array([2439.7, 6051.8, 6371, 3389.7, 69911, 58232, 25362, 24622])

volumes = 4/3 * np.pi * radii**3
print(volumes)
```

Radii are ordered from Mercury to Neptune; volumes are in cubic kilometres. It works and returns results quickly. It's time to scale it up.

___

# 03. Scaling Up <a name="scaling-up"></a>

```python
radii = np.random.randint(1, 1000, 1000000)
volumes = 4/3 * np.pi * radii**3
print(volumes)
```

To see how the approach scales, I generated one million random whole-number from 1 to 999. The calculation line is exactly the same as before.

The result is returned in a fraction of a second. Amazing! It shows how impressive NumPy is at mathematical calculations.

___

# 04. Learnings <a name="learnings"></a>

There were definitely other ways we could have done this, but using NumPy gives us a really clean and really fast way of doing it. It's so fast because a single NumPy array can only hold one data type, while a list or a tuple, for example, can hold many different types. That limit is a huge benefit because it lets NumPy hand the task over to the highly optimised C code it's built on. The result is a huge boost in computation speed compared with the normal Python way of doing things, like using a for loop with a list, where the data type of every item has to be checked as the loop goes through it. When there are a lot of iterations, that takes a lot of time.

___

Cover image planet textures: [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Rendered as spheres for this post.

