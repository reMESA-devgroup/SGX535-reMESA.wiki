Welcome to the reMESA Wiki!

reMESA is a project focused on reverse-engineering older PowerVR GPUs and developing open-source drivers for them.

It started in September 2026 with the PowerVR SGX535 found in Intel's GMA 500 (Poulsbo). What began as an attempt to understand how this old GPU worked eventually turned into a working hardware rendering experiment, and later into a much larger driver development project.

I'm currently working on two projects:

SGX535-reMESA

"SGX535-reMESA on GitHub" (https://github.com/gabrieelgama/SGX535-reMESA)

This is where everything started.

The SGX535 was used in some Intel Atom systems around 2008, including the Dell Inspiron Mini 12 I'm using for hardware testing.

So far, I've managed to get triangles, indexed geometry, depth writes, and GLXGears running on the actual GPU. GLXGears has also been running at the laptop's native 1280×800 resolution.

There's still plenty of work to do. The driver isn't finished, and I'm currently working on memory management, command submission, synchronization, and integrating the newer execution path into the kernel driver.

The long-term goal is to have a usable Mesa/Gallium driver rather than just a collection of hardware experiments.

SGX544-reMESA

"SGX544-reMESA on GitHub" (https://github.com/gabrieelgama/SGX544-reMESA)

This is a separate project focused on the PowerVR SGX544.

Most of the work here currently involves studying old driver binaries, shader compilation, USSE instructions, and the differences between PowerVR hardware revisions.

It's still in the early reverse-engineering stage. The goal is eventually to get real hardware rendering working here too.

Documentation

I'll use this wiki to keep technical notes, explain how different parts of the GPUs work, and document things that might be useful to anyone interested in working on these chips.

Some of the information comes from experiments on real hardware, while other parts come from studying old drivers and documentation. I'll try to make that distinction clear whenever possible.

A few pages I'm planning to add:

- [[SGX535 Hardware Notes]]
- [[SGX535 Memory Management]]
- [[SGX535 Command Submission]]
- [[SGX535 Mesa Driver]]
- [[SGX544 Research]]
- [[PowerVR USSE]]
- [[Hardware Testing]]
- [[Useful References]]

Not all of these pages exist yet. I'll add them as development continues.

Contributing

If you have experience with PowerVR, Mesa, Linux DRM, or reverse engineering, contributions are welcome!

Old documentation, hardware testing, corrections, and technical discussions are also appreciated. Even small findings can be useful when dealing with hardware this poorly documented.

You can open an issue or pull request in either repository.

A small note

Most of the development is done on my Samsung Galaxy Tab S7, running Linux through PRoot. The Dell Inspiron Mini 12 is used for testing the SGX535 on actual hardware.

Yes, I'm developing a graphics driver for a 2008 GPU on an Android tablet. 😂

Thanks for checking out the project!

— Gama