# **Overall impact of the Port**

Is the stack-direction the same as x86?
>yes

Is the code for a little-endian architecture?
>yes

If either of the above questions is “no”, it will result in a highly invasive port. We cannot accept it.

How is this architecture different from x64 or ARM64?
This could be about data representations, flag bits, atomics, special registers, special constraints on registers, and things of that nature. It could also be if it is 32 bit.

>Register x0 is hardwired with all bits equal to 0.

>32bit value is always sign extned into 64 bit whatever signed or unsigned.

> vector register have a different register file with float registers.

Do you expect that changes will be needed to the design or architecture of the JITs to support this architecture? Or would you be ok without JIT support?  

> There is no need to change the design of the jit architecture, but a pass will be added to the register stage to handle vector register allocation as I have done in v8.

Any other comments regarding the technical impact of porting to this architecture.
Relevant information may be:

A proof of concept / prototype demonstrating the complexity of the port
A detailed analysis of the SpiderMonkey codebase and target architecture.
Whether the port is similar to existing third-party SpiderMonkey ports.

> no


# **Maintenance of the port**

SpiderMonkey is an actively developed project, the SpiderMonkey team is not responsible for independent ports. Maintaining a port requires multiple hours per week of dedicated work. At times, when larger changes are made to the engine, this may grow to several days to several weeks. To make sure the port is successful, we want to understand what resources you have available to maintain it.

Who will be the contact person(s) of this project?
> luyahan(yahan@iscas.ac.cn)

> Qiu Ji(qiuji@iscas.ac.cn)

> Wei wu(lazyparser@gmail.com)

Do the contact person(s) have dedicated time to maintain the port?
> luyahan(yahan@iscas.ac.cn)

Do you have a plan for testing the port (continuous integration or similar)
> PLCT has a web(https://ci.rvperf.org/) to test riscv software. We can add Spidermonkey on it.

Any other comments about maintenance?
Relevant information might be:

The port has funding
You have experience maintaining similar size projects
You are involved in developing spidermonkey in general
> I am also maintaining the v8 riscv backend.

> PLCT Lab provides financial support.


# **Establishing relevance of the port**

Finally, we want to understand what communities this port serves. It helps us determine the relevance and the importance of the work

How commonly used is the architecture you are targeting?
> Operating system distributions such as openeuler, ubuntu, fedora and deepian already support the riscv64 architecture. 

> Opensource software:
> * [LibreOffice](https://www.phoronix.com/news/LibreOffice-RISC-V-64-bit-Build) support riscv64
> * [Opencv](https://github.com/opencv/opencv/pull/20278) support rvv1.0.
> * [Chromium](https://groups.google.com/a/groups.riscv.org/g/sw-dev/c/PCGVIH2dDJg?pli=1) be built successfully for riscv64.
> * [v8](https://chromium-review.googlesource.com/c/v8/v8/+/2571344) supoort riscv64 backend.

> RISCV64 ip designs have been released by Sifive and licensed to chip manufacturers for production.

What use cases does SpiderMonkey running on this port open up which were closed before?
> Firefox will enable jit on  Operating system distributions which support riscv64.

What use case(s) does this open for Firefox?
> no

Is there a business case for this port for Mozilla or Firefox?
>  no

Any other comments regarding impacts the port may have more broadly?
Relevant information may be:

Planned work not captured by the above questions
> no

Do you have any further information you’d like us to know?
> PLCT Lab, ISCAS will be maintained on a long-term basis as the main port maintainer/unit.