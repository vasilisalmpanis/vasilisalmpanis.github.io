---
title: 'My journey in the Linux Kernel Mentorship Program'
description: 'How I got one of my first patches merged into the Linux kernel'
pubDate: 'Dec 24 2026'
---

#### Why get into the kernel in the first place?
I got into programming from a non-traditional background. From agriculture, fate brought
me to [42 Wolfsburg](https://42wolfsburg.de), a coding school whose principles are based on
peer-to-peer learning and learning how to learn. There I learned systems programming
in C and C++ and all the nitty-gritty details of how operating systems work.
At **42** we were required to use Ubuntu as our operating system, and from the very beginning
I fell in love with the freedom and the developer experience it provides.

After the mandatory core curriculum, I joined the advanced core, where I was introduced to more
complex problems. My attention was immediately captivated by a series of projects about the Linux
kernel based on The Eudyptula Challenge. I started off with simple Linux kernel "Hello World" modules,
moving up to more complex things that would help me understand the basics of how Linux operates.

By this time, I had already secured an internship with [CloudLinux](https://cloudlinux.com) as part
of the **KernelCare** team. There I would be responsible for producing Linux kernel livepatches for
enterprise servers, securing them against thousands of vulnerabilities. In my mind, this would
bring me closer to my first ever contribution to Linux. Indeed, my time at CloudLinux gave me valuable
insight into all sorts of subsystems, and the restrictions of livepatching made me understand the
whole stack, from the hardware to the kernel and up to userspace, even better.

At this point I was convinced that this was the path I wanted to follow in my professional career. I wanted
to work with operating systems, specifically Linux, and be part of the open source community. While working
at CloudLinux, I saw that my manager had been a mentee in the Linux Kernel Mentorship Program, and this is how
I learned about it. Then, when the next round of applications opened, I knew what I had to do. I applied, and I got accepted.

#### Choosing a subsystem

Choosing the subsystem you want to work on was extremely difficult for me because of all the options. The
complexity of each subsystem is enormous, so you shouldn't go for all of them at once.
Due to my work, I was already familiar with [syzbot](https://syzkaller.appspot.com/upstream). Syzbot is great.
It provides reports, reproducers, the commits where the bug was found and everything you need to validate that
your fix is correct. So I didn't choose the bug, I let the bug choose me. I went through
all the bugs on the page that had a known reproducer and no patch on the list, and tried to solve them.

#### My first patch

The bug that chose me was a [memory leak in io_uring](https://syzkaller.appspot.com/bug?extid=2cd473471e77bda12b0e).
io_uring allows asynchronous I/O. Userspace puts requests in a queue shared with the kernel, and the kernel puts
the completed results in another one. One of the requests is the NOP, which, as the name suggests, does no real work.
So how is it possible that a request that does nothing leaks memory?

As it turns out, NOP can be asked to optionally grab a file, just like a real request would, and there are two ways
to achieve that:

- **Normal files**: the kernel looks up the file descriptor and takes a reference to the file. When the request
completes, that reference has to be dropped.
- **Fixed files**: the file was registered with the ring in advance, so the request must not drop a reference
to it on completion.

The problem was that there were also two flags to say "this is a fixed file":

- `IOSQE_FIXED_FILE` is the generic one that works for every request.
- `IORING_NOP_FIXED_FILE` is specific to NOP.

When grabbing the file, the code only looked at the NOP flag:

```c
if (nop->flags & IORING_NOP_FIXED_FILE) {
	req->file = io_file_get_fixed(req, nop->fd, issue_flags);
	req->flags |= REQ_F_FIXED_FILE;
} else {
	req->file = io_file_get_normal(req, nop->fd);
}
```

When releasing it, the code looked at `REQ_F_FIXED_FILE`, which the generic flag also sets:

```c
if (!(req->flags & REQ_F_FIXED_FILE) && req->file)
	fput(req->file);
```

So the two sides disagreed when you set only the generic flag. The file is taken as normal but not released on
completion, so it leaks.

The fix was to make both sides look at the same flag. While preparing the request, I translate the NOP flag into
the generic one:

```c
if (nop->flags & IORING_NOP_FIXED_FILE)
	req->flags |= REQ_F_FIXED_FILE;
```

From then on, only `REQ_F_FIXED_FILE` decides how the file is grabbed, the same way it already worked for
every other request.

#### Building and debugging

Linux infrastructure and tooling have come a long way. Nowadays, tracing, eBPF and debug kernels are everything
one needs to fix bugs. While tracking down the bug, I used [virtme-ng](https://github.com/arighi/virtme-ng) to compile
and boot the kernel quickly between iterations of my patches, using the `.config` file that syzbot used to find the bug.
That way I could iterate fast, without having to either install the kernel on my machine or create virtual
machines by hand. While at it, I used **ftrace** and **perf** for debugging. The reproducer was making many requests,
but by combining these tools with kmemleak while running it, I managed to pinpoint that the bug was coming from
the NOP request. This basically led me to the fix.

#### Sending the patch

The Linux kernel uses mailing lists and **git send-email** instead of pull requests. You create your commit in git,
check it using **checkpatch.pl**, a script that makes sure that you follow the Linux kernel coding style, and once
that is green, you can send it off.

The commit message matters as much as the code. In mine I explained how the leak happens and included the kmemleak
report. I also added a few tags:

- `Fixes:` points to the commit that introduced the bug.
- `Reported-by:` gives credit to syzbot for finding it.
- `Cc: stable@vger.kernel.org` asks for the fix to be backported to the stable kernels.

Recently a tool has been developed that automates a lot of the difficult and mundane parts of sending patches. This
tool is called [b4](https://b4.docs.kernel.org/en/latest/). I have used it throughout the last few months for most of my
recent contributions, and it has proven itself to be extremely useful.

I sent the patch on the 15th of June, and less than a day later Jens Axboe, the maintainer of io_uring, had applied it.
You can find it in the kernel tree as commit
[2564ca2e31bd](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2564ca2e31bd).

#### The rest of my contributions

After the first patch I kept going through the syzbot list. These are the rest of my patches that got merged:

- **futex** ([4903ab0c83f0](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4903ab0c83f0)): a small cleanup that removes an unnecessary NULL check before `kvfree()`, found with Coccinelle.
- **configfs** ([a7c1290eef60](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=a7c1290eef60), [f06c2d26d199](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f06c2d26d199)): two patches for races between creating a symlink
and removing the directory it points to, one of which was a use-after-free.
- **USB gadget, f_uac1_legacy** ([ba4bbac98e65](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ba4bbac98e65)): the ALSA devices were closed twice when binding the
function failed.
- **USB gadget, pch_udc** ([54d2414e0af1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=54d2414e0af1)): when probe failed, the error path tried to remove a gadget that
had never been added.
- **i2c** ([b15b548d52b4](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b15b548d52b4)): a use-after-free when a new device was created while its adapter was being removed.
- **NFS** ([5c3adcaf6f99](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5c3adcaf6f99)): a use-after-free where memory shared by two kobjects could be freed before both
were released.
- **block** ([e0f2224433b1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e0f2224433b1)): a cached timestamp was not dropped after a flush, which made the disk
stats wrong. I sent this one as part of my work at Virtuozzo.

Following the bugs instead of a subsystem meant that I had to learn a new part of the kernel almost every time.

#### Final thoughts

I started this program wanting to get closer to the Linux kernel, and I finished it with patches merged in
several subsystems. If you are thinking about applying, do it. You don't need to understand the whole kernel to
start, you only need one bug.

I want to thank my mentors, Shuah Khan, Jori Koolstra and Brigham Campbell, for their time and guidance. I also want to
thank my fellow mentees, and the maintainers and reviewers who took the time to look at my patches.
