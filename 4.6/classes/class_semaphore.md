:::::::: document
  ------------- ------
  github_url:   hide
  ------------- ------

::::::: {#semaphore .section}
[]{#class-semaphore}

# Semaphore

**Inherits:** :ref:\`RefCounted\<class_RefCounted\>\` **\<**
:ref:\`Object\<class_Object\>\`

A synchronization mechanism used to control access to a shared resource
by :ref:\`Thread\<class_Thread\>\`s.

::: {#description .classref-introduction-group .section}
## Description

A synchronization semaphore that can be used to synchronize multiple
:ref:\`Thread\<class_Thread\>\`s. Initialized to zero on creation. For a
binary version, see :ref:\`Mutex\<class_Mutex\>\`.

**Warning:** Semaphores must be used carefully to avoid deadlocks.

**Warning:** To guarantee that the operating system is able to perform
proper cleanup (no crashes, no deadlocks), these conditions must be met:

- When a **Semaphore**\'s reference count reaches zero and it is
  therefore destroyed, no threads must be waiting on it.
- When a :ref:\`Thread\<class_Thread\>\`\'s reference count reaches zero
  and it is therefore destroyed, it must not be waiting on any
  semaphore.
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

  ----------------------------- ------------------------------------------------------------------------------------
  \|void\|                      :ref:\`post\<class_Semaphore_method_post\>\`(count: :ref:\`int\<class_int\>\` = 1)
  :ref:\`bool\<class_bool\>\`   :ref:\`try_wait\<class_Semaphore_method_try_wait\>\`()
  \|void\|                      :ref:\`wait\<class_Semaphore_method_wait\>\`()
  ----------------------------- ------------------------------------------------------------------------------------
:::

------------------------------------------------------------------------

::: {#method-descriptions .classref-descriptions-group .section}
## Method Descriptions

\|void\| **post**(count: :ref:\`int\<class_int\>\` = 1)
:ref:\`🔗\<class_Semaphore_method_post\>\`

Lowers the **Semaphore**, allowing one thread in, or more if
`count`{.docutils .literal} is specified.

------------------------------------------------------------------------

:ref:\`bool\<class_bool\>\` **try_wait**()
:ref:\`🔗\<class_Semaphore_method_try_wait\>\`

Like :ref:\`wait()\<class_Semaphore_method_wait\>\`, but won\'t block,
so if the value is zero, fails immediately and returns `false`{.docutils
.literal}. If non-zero, it returns `true`{.docutils .literal} to report
success.

------------------------------------------------------------------------

\|void\| **wait**() :ref:\`🔗\<class_Semaphore_method_wait\>\`

Waits for the **Semaphore**, if its value is zero, blocks until
non-zero.
:::
:::::::
::::::::
