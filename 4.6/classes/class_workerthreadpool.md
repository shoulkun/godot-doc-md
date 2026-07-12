:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#workerthreadpool .section}
[]{#class-workerthreadpool}

# WorkerThreadPool

**Inherits:** :ref:\`Object\<class_Object\>\`

A singleton that allocates some :ref:\`Thread\<class_Thread\>\`s on
startup, used to offload tasks to these threads.

::: {#description .classref-introduction-group .section}
## Description

The **WorkerThreadPool** singleton allocates a set of
:ref:\`Thread\<class_Thread\>\`s (called worker threads) on project
startup and provides methods for offloading tasks to them. This can be
used for simple multithreading without having to create
:ref:\`Thread\<class_Thread\>\`s.

Tasks hold the :ref:\`Callable\<class_Callable\>\` to be run by the
threads. **WorkerThreadPool** can be used to create regular tasks, which
will be taken by one worker thread, or group tasks, which can be
distributed between multiple worker threads. Group tasks execute the
:ref:\`Callable\<class_Callable\>\` multiple times, which makes them
useful for iterating over a lot of elements, such as the enemies in an
arena.

Here\'s a sample on how to offload an expensive function to worker
threads:

The above code relies on the number of elements in the
`enemies`{.docutils .literal} array remaining constant during the
multithreaded part.

**Note:** Using this singleton could affect performance negatively if
the task being distributed between threads is not computationally
expensive.
:::

::: {#tutorials .classref-introduction-group .section}
## Tutorials

- :doc:\`Using multiple threads
  \<../tutorials/performance/using_multiple_threads\>\`
- :doc:\`Thread-safe APIs
  \<../tutorials/performance/thread_safe_apis\>\`
:::

::: {#methods .classref-reftable-group .section}
## Methods

  -------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  :ref:\`int\<class_int\>\`                    :ref:\`add_group_task\<class_WorkerThreadPool_method_add_group_task\>\`(action: :ref:\`Callable\<class_Callable\>\`, elements: :ref:\`int\<class_int\>\`, tasks_needed: :ref:\`int\<class_int\>\` = -1, high_priority: :ref:\`bool\<class_bool\>\` = false, description: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`int\<class_int\>\`                    :ref:\`add_task\<class_WorkerThreadPool_method_add_task\>\`(action: :ref:\`Callable\<class_Callable\>\`, high_priority: :ref:\`bool\<class_bool\>\` = false, description: :ref:\`String\<class_String\>\` = \"\")
  :ref:\`int\<class_int\>\`                    :ref:\`get_caller_group_id\<class_WorkerThreadPool_method_get_caller_group_id\>\`() \|const\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_caller_task_id\<class_WorkerThreadPool_method_get_caller_task_id\>\`() \|const\|
  :ref:\`int\<class_int\>\`                    :ref:\`get_group_processed_element_count\<class_WorkerThreadPool_method_get_group_processed_element_count\>\`(group_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_group_task_completed\<class_WorkerThreadPool_method_is_group_task_completed\>\`(group_id: :ref:\`int\<class_int\>\`) \|const\|
  :ref:\`bool\<class_bool\>\`                  :ref:\`is_task_completed\<class_WorkerThreadPool_method_is_task_completed\>\`(task_id: :ref:\`int\<class_int\>\`) \|const\|
  \|void\|                                     :ref:\`wait_for_group_task_completion\<class_WorkerThreadPool_method_wait_for_group_task_completion\>\`(group_id: :ref:\`int\<class_int\>\`)
  :ref:\`Error\<enum_@GlobalScope_Error\>\`   :ref:\`wait_for_task_completion\<class_WorkerThreadPool_method_wait_for_task_completion\>\`(task_id: :ref:\`int\<class_int\>\`)
  -------------------------------------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

:ref:\`int\<class_int\>\` **add_group_task**(action:
:ref:\`Callable\<class_Callable\>\`, elements:
:ref:\`int\<class_int\>\`, tasks_needed: :ref:\`int\<class_int\>\` = -1,
high_priority: :ref:\`bool\<class_bool\>\` = false, description:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_WorkerThreadPool_method_add_group_task\>\`

Adds `action`{.docutils .literal} as a group task to be executed by the
worker threads. The :ref:\`Callable\<class_Callable\>\` will be called a
number of times based on `elements`{.docutils .literal}, with the first
thread calling it with the value `0`{.docutils .literal} as a parameter,
and each consecutive execution incrementing this value by 1 until it
reaches `element - 1`{.docutils .literal}.

The number of threads the task is distributed to is defined by
`tasks_needed`{.docutils .literal}, where the default value
[`-1`{.docutils .literal}](.pre) means it is distributed to all worker
threads. `high_priority`{.docutils .literal} determines if the task has
a high priority or a low priority (default). You can optionally provide
a `description`{.docutils .literal} to help with debugging.

Returns a group task ID that can be used by other methods.

**Warning:** Every task must be waited for completion using
:ref:\`wait_for_task_completion()\<class_WorkerThreadPool_method_wait_for_task_completion\>\`
or
:ref:\`wait_for_group_task_completion()\<class_WorkerThreadPool_method_wait_for_group_task_completion\>\`
at some point so that any allocated resources inside the task can be
cleaned up.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **add_task**(action:
:ref:\`Callable\<class_Callable\>\`, high_priority:
:ref:\`bool\<class_bool\>\` = false, description:
:ref:\`String\<class_String\>\` = \"\")
:ref:\`🔗\<class_WorkerThreadPool_method_add_task\>\`

Adds `action`{.docutils .literal} as a task to be executed by a worker
thread. `high_priority`{.docutils .literal} determines if the task has a
high priority or a low priority (default). You can optionally provide a
`description`{.docutils .literal} to help with debugging.

Returns a task ID that can be used by other methods.

**Warning:** Every task must be waited for completion using
:ref:\`wait_for_task_completion()\<class_WorkerThreadPool_method_wait_for_task_completion\>\`
or
:ref:\`wait_for_group_task_completion()\<class_WorkerThreadPool_method_wait_for_group_task_completion\>\`
at some point so that any allocated resources inside the task can be
cleaned up.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caller_group_id**() \|const\|
:ref:\`🔗\<class_WorkerThreadPool_method_get_caller_group_id\>\`

Returns the task group ID of the current thread calling this method, or
[`-1`{.docutils .literal}](.pre) if invalid or the current thread is not
part of a task group.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\` **get_caller_task_id**() \|const\|
:ref:\`🔗\<class_WorkerThreadPool_method_get_caller_task_id\>\`

Returns the task ID of the current thread calling this method, or
[`-1`{.docutils .literal}](.pre) if the task is a group task, invalid or
the current thread is not part of the thread pool (e.g. the main
thread).

Can be used by a task to get its own task ID, or to determine whether
the current code is running inside the worker thread pool.

**Note:** Group tasks have their own IDs, so this method will return
[`-1`{.docutils .literal}](.pre) for group tasks.

------------------------------------------------------------------------

:ref:\`int\<class_int\>\`
**get_group_processed_element_count**(group_id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WorkerThreadPool_method_get_group_processed_element_count\>\`

Returns how many times the :ref:\`Callable\<class_Callable\>\` of the
group task with the given ID has already been executed by the worker
threads.

**Note:** If a thread has started executing the
:ref:\`Callable\<class_Callable\>\` but is yet to finish, it won\'t be
counted.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_group_task_completed**(group_id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WorkerThreadPool_method_is_group_task_completed\>\`

Returns `true`{.docutils .literal} if the group task with the given ID
is completed.

**Note:** You should only call this method between adding the group task
and awaiting its completion.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **is_task_completed**(task_id:
:ref:\`int\<class_int\>\`) \|const\|
:ref:\`🔗\<class_WorkerThreadPool_method_is_task_completed\>\`

Returns `true`{.docutils .literal} if the task with the given ID is
completed.

**Note:** You should only call this method between adding the task and
awaiting its completion.

------------------------------------------------------------------------

\|void\| **wait_for_group_task_completion**(group_id:
:ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_WorkerThreadPool_method_wait_for_group_task_completion\>\`

Pauses the thread that calls this method until the group task with the
given ID is completed.

------------------------------------------------------------------------

:ref:\`Error\<enum_@GlobalScope_Error\>\`
**wait_for_task_completion**(task_id: :ref:\`int\<class_int\>\`)
:ref:\`🔗\<class_WorkerThreadPool_method_wait_for_task_completion\>\`

Pauses the thread that calls this method until the task with the given
ID is completed.

Returns :ref:\`@GlobalScope.OK\<class_@GlobalScope_constant_OK\>\` if
the task could be successfully awaited.

Returns
:ref:\`@GlobalScope.ERR_INVALID_PARAMETER\<class_@GlobalScope_constant_ERR_INVALID_PARAMETER\>\`
if a task with the passed ID does not exist (maybe because it was
already awaited and disposed of).

Returns
:ref:\`@GlobalScope.ERR_BUSY\<class_@GlobalScope_constant_ERR_BUSY\>\`
if the call is made from another running task and, due to task
scheduling, there\'s potential for deadlocking (e.g., the task to await
may be at a lower level in the call stack and therefore can\'t
progress). This is an advanced situation that should only matter when
some tasks depend on others (in the current implementation, the tricky
case is a task trying to wait on an older one).
:::
:::::::
::::::::
