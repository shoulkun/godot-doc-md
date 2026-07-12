allow_comments
:   False

# Performance {#doc_performance}

## Introduction

Godot follows a balanced performance philosophy. In the performance world, there are always tradeoffs, which consist of trading speed for usability and flexibility. Some practical examples of this are:

- Rendering large amounts of objects efficiently is easy, but when a large scene must be rendered, it can become inefficient. To solve this, visibility computation must be added to the rendering. This makes rendering less efficient, but at the same time, fewer objects are rendered. Therefore, the overall rendering efficiency is improved.
- Configuring the properties of every material for every object that needs to be rendered is also slow. To solve this, objects are sorted by material to reduce the costs. At the same time, sorting has a cost.
- In 3D physics, a similar situation happens. The best algorithms to handle large amounts of physics objects (such as SAP) are slow at insertion/removal of objects and raycasting. Algorithms that allow faster insertion and removal, as well as raycasting, will not be able to handle as many active objects.

And there are many more examples of this! Game engines strive to be general-purpose in nature. Balanced algorithms are always favored over algorithms that might be fast in some situations and slow in others, or algorithms that are fast but are more difficult to use.

Godot is not an exception to this. While it is designed to have backends swappable for different algorithms, the default backends prioritize balance and flexibility over performance.

With this clear, the aim of this tutorial section is to explain how to get the maximum performance out of Godot. While the tutorials can be read in any order, it is a good idea to start from [doc_general_optimization](#doc_general_optimization).

## Common


- [general_optimization](tutorials/performance/general_optimization.md)
- [using_servers](tutorials/performance/using_servers.md)

## CPU


- [cpu_optimization](tutorials/performance/cpu_optimization.md)

## GPU


- [gpu_optimization](tutorials/performance/gpu_optimization.md)
- [using_multimesh](tutorials/performance/using_multimesh.md)
- [pipeline_compilations](tutorials/performance/pipeline_compilations.md)

## 3D


- [optimizing_3d_performance](tutorials/performance/optimizing_3d_performance.md)
- [index](tutorials/performance/vertex_animation/index.md)

## Threads


- [using_multiple_threads](tutorials/performance/using_multiple_threads.md)
- [thread_safe_apis](tutorials/performance/thread_safe_apis.md)
