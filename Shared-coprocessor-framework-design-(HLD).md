Shared coprocessor framework elements
=====================================

Sharing coprocessor implementation consists of following major logical parts:

1. Generic coprocessor support code
2. Generic coprocessor scheduling code
3. Platform common code
4. Userspace tools

Listed above parts implement generic initialization operations and provides generic operation logic
and interfaces for the platform specific implementations.

In order to let XEN provide sharing of some particular coprocessor with desired scheduling logic following platform/algorithm specific parts should be implemented by solution provider:
* Coprocessor platform operations
* Specific scheduling algorithm

Following are described design details and interfaces of each major part:

1. Generic coprocessor support code
--------------------------------
Generic coprocessor support code is placed in files:
     xen/arch/arm/coproc.c
     xen/arch/arm/coproc.h

This code does implements different initialization/deinitialization functions and generic context switching logic. 

The code does exposes following interface:

    struct coproc_device { ... }

This structure represents a particular real coprocessor in the system. Each coprocessor IP shared within the system using the framework will have such unique structure associated. The structure holds resources (irqs, mmio ranges), operations,  links to different lists, this coprocessor is assigned to, etc.

    struct vcoproc_ops { ... }
This structure describes coprocessor specific operations the framework will issue during its operation. These operations are platform specific and should be implemented by solution provider.

    enum vcoproc_state { ... }
This enum describes states of the virtual coprocessor. These states are changed during the framework operation.

    struct vcoproc_instance { ... }
This structure describes a virtual coprocessor which is an instantiation of a some coprocessor for a particular domain. Virtual coprocessor is per domain and per coproc unique. It is assigned to a per domain list as a domain resource. Also it is assigned to a per coprocessor list of the virtual coprocessors scheduled on a physical coprosessor.

    void coproc_init(void);
This is a shared coprocessor framework initialization function.

    int coproc_register(struct coproc_device *);

This is a function to register some particular coprocessor into the framework. This function should be called by platform specific code for registration.
There is no unregister callback due to the fact that currently the framework is designed to be one time initialized without hot plug/unplug support.

    int vcoproc_domain_init(struct domain *);
This function initializes a per-domain vcoproc infrastructure.

    void vcoproc_domain_free(struct domain *);
This function deinitializes a per-domain vcoproc infrastructure.

    int coproc_do_domctl(struct xen_domctl *, struct domain *,
                         XEN_GUEST_HANDLE_PARAM(xen_domctl_t));
This function is a handler for a XEN_DOMCTL_attach_coproc. It does attach the vcoproc to the new DomU guest being created.

    s_time_t vcoproc_context_switch(struct vcoproc_instance *,
                                    struct vcoproc_instance *);
This function is a generic context switch handler called by a generic scheduling code in order to switch context running on the coprocessor. 
Return value is a time to wait if the coprocessor can not unload currently running context. If 0 is returned, the context is switched successfully.

    int coproc_release_vcoprocs(struct domain *);
This function deinitializes a per-domain vcoproc infrastructure.

2. Generic coprocessor scheduling code
--------------------------------------
Generic coprocessor support code is placed in files:
     xen/arch/arm/schedule.c
     xen/arch/arm/schedule.h

This code does implements generic scheduler initialization and provides scheduling operations both for the generic support and platform specific code.

The code does exposes following interface:

    struct vcoproc_task_slice { ... }

This structure presents the decision taken by the scheduling algorithm.

    struct vcoproc_schedule_data { ... }

This structure presents the generic scheduling data per each coproc.

    struct vcoproc_scheduler { ... }

This structure presents the particular scheduling algorithm with its operations and data. Generic scheduling code uses those operations in order to initialize/deinitialize algorithm, acquire a scheduling decision from it or provide it an information about a virtual coprocessor(s) state changes.

    struct vcoproc_scheduler *vcoproc_scheduler_init(struct coproc_device *);
This function **__TBD__**

    int vcoproc_scheduler_vcoproc_init(struct vcoproc_scheduler *,
                                       struct vcoproc_instance *);

    int vcoproc_scheduler_vcoproc_destroy(struct vcoproc_scheduler *,
                                          struct vcoproc_instance *);

    void vcoproc_schedule(struct vcoproc_scheduler *);

    void vcoproc_sheduler_vcoproc_wake(struct vcoproc_scheduler *,
                                       struct vcoproc_instance *);

    void vcoproc_sheduler_vcoproc_sleep(struct vcoproc_scheduler *,
                                        struct vcoproc_instance *);

    void vcoproc_sheduler_vcoproc_yield(struct vcoproc_scheduler *,
                                        struct vcoproc_instance *);
    













3. Platform common code
-----------------------

4. Userspace tools
------------------

**_TBD_**



Shared coprocessor framework integration
========================================

Shared coprocessor framework compilation time configuration
===========================================================

Shared coprocessor framework runtime configuration
==================================================

Device tree bindings
====================




