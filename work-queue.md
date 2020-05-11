### work queue
#### Overview
`workqueue` provide an interface which can let designer create kernel thread and assign task to this kernel thread.<br>
![work queue struct](https://user-images.githubusercontent.com/47552599/81529674-e9300200-9391-11ea-99a0-97d2a8543462.jpg)<br>
struct `workqueue_struct` maintain a list of abstract cpu object which can used to execute task(work_struct) 
```c
struct workqueue_struct{
    struct cpu_workqueue_struct *cpu_wq;
    struct list_head list;
    const char *name;
    int singlethread;
    int freezeable;
    int rt;
}
```

```c
struct cpu_workqueue_struct{
    spinlock_t lock;
    struct list_head worklist;
    wait_queue_head_t more_work;
    struct work_struct *current_work;
    struct workqueue_struct *wq;
    struct task_struct *thread;
} __cacheline_aligened;
```

```c
struct work_struct{
    unsigned long pending;
    struct list_head entry;
    void (*func) (void *);
    void *data;
    void *wq_data;
    struct timer_list timer;
}
```
#### How to use
* calling `create_workqueue(const char *name)` or `create_singlethread_workqueue(const char *name)` to get a `workqueue_struct` instance.
* calling macro `INIT_WORK(struct work_struct *, void (*)(struct work_struct*), void*)` to assign callback function to work_struct structure. 
* enable task by calling `queue_work(struct workqueue_struct*, struct work_struct*)` or schudule_work(struct work_struct*)
#### Notice
* `schedule_work` vs `queue_work`:
```c
define at linux/include/linux/workqueue.h
static inline bool schedule_work(struct work_struct *work) {
    return queue_work(system_wq, work);
}
```
`system_wq` is the default workqueue of kernel, as the code we can know the different between `schedule_work` and `queue_work` is that task will all register to default workqueue of kernel when calling `schedule_work`, and calling `queue_work` can register task to custom workqueue. 

#### Reference
[workqueue --最清晰的讲解](https://www.cnblogs.com/zxc2man/p/6604290.html)