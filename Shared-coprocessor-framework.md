Ideas and notes would be here.

# Abstract

The main idea of the coprocessor sharing is to let different domains use coprocessor resources concurrently and independently within some time share. 

It is targeted capability of different domains to run concurrently different firmware on the coproc. This target implies that there is a way to switch coproc execution context externally from the main CPU which is running a hypervisor.

From our previous experience it is clear that complexity and predictability of a coprocessor externally issued context switching process defines the accuracy of the coproc scheduling and resources allocation for domains as well as scheduling overhead.

Another target is having no changes in coproc firmware and drivers running by domains. This target could be compromised for implementations supported coprocs which are not designed for externally issued context switching and correspondent support would be introduced into the firmware and the driver.

Due to the fact that some domain assigned a vcoproc could access coproc when it is running another domain context, hypervisor should implement iomem access emulation for domains which are not provided coproc at the moment of access.

Interrupts from coproc should be effectively delivered to the domain which context is being running at the moment of the interrupt.

It is assumed that the coproc has an iommu associated or correspondent system level iommu (i.e. arm smmu) owned by hypervisor controls coproc memory access. In case of only having coproc associated iommu hypervisor is also responsible to handle that iommu setup (i.e. in a way of iomem access emulation).

The coproc framework should provide an interface for implementation and integration of schedulers with different scheduling algorithms.

**coproc PRMC (who does, how to handle domains PRCM operations)?**

* [[Shared coprocessor framework requirements|Shared coprocessor framework requirements]]
* [[Shared coprocessor framework design|Shared coprocessor framework design]]


