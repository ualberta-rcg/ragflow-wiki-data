---
title: "Standard software environments"
slug: "standard_software_environments"
lang: "base"

source_wiki_title: "Standard software environments"
source_hash: "7b7bedc3e7aade4c6c7b2c9269447b5b"
last_synced: "2026-11-29T03:34:07.360668+00:00"
last_processed: "2026-11-29T04:39:32.321087+00:00"

tags:
  []

keywords:
  - "Linux kernel 3.10"
  - "CUDA‑aware MPI"
  - "StdEnv"
  - "Python extensions"
  - "CPU architecture optimizations"
  - "AVX2"
  - "module load StdEnv/2026"
  - "AVX512 instructions"
  - "compatibility layer"
  - "GCC 12.3.0"
  - "GNU C Library"
  - "Linux Kernel version"
  - "gcc module"
  - "mathematical function optimizations"
  - "Gentoo Prefix"

questions:
  - "What are the currently supported standard software environments and their default compiler, MPI, and CUDA versions?"
  - "What performance improvements and default module changes were introduced in StdEnv/2023 compared to earlier environments?"
  - "Why is StdEnv/2020 deprecated, and what limitations does it have on newer systems?"
  - "What compatibility layer tool was adopted for the 2020 release, replacing the one used in the 2016.4 and 2018.3 versions?"
  - "How did the minimum Linux kernel requirement change in the 2020 version, and which CentOS releases are affected by this change?"
  - "What modifications were introduced to Python extensions and the module system in the 2020 environment, and how can users locate these extensions using module commands?"
  - "How did introducing CPU‑architecture‑specific optimizations at a lower software level eliminate the need to load the gcc module?"
  - "What benefits does the newer GNU C Library provide, particularly regarding mathematical function performance?"
  - "Why does the updated GNU C Library increase the minimum required version of the Linux kernel?"

status:
  downloaded: true
  converted: true
  tagged: false
  keywords_generated: true
  ragflow_synced: true
  qa_generated: false
---

For questions about migration to different standard environments, please see [Migration to the new standard environment](../clusters/migration_to_the_new_standard_environment.md).

## What are standard software environments?
Our software environments are provided through a set of [modules](utiliser_des_modules.md) which allow you to switch between different versions of software packages. These modules are organized in a tree structure with the trunk made up of typical utilities provided by any Linux environment. Branches are compiler versions and sub-branches are versions of MPI or CUDA.

Standard environments identify combinations of specific compiler and MPI modules that are used most commonly by our team to build other software. These combinations are grouped in modules named `StdEnv`.

As of November 2026, there are five such standard environments, versioned 2026, 2023, 2020, 2018.3 and 2016.4, with each new version incorporating major improvements. **Only versions 2026 and 2023 are actively supported.**

This page describes these changes and explains why you should upgrade to a more recent version.

In general, new versions of software packages will get installed with the newest software environment.

### `StdEnv/2026`
This is the most recent iteration of our software environment.
It uses GCC 15.3.0, Intel 2026.1, CUDA 13.3 and Open MPI 5.0.10 as defaults.

To activate this environment, use the command
```bash
module load StdEnv/2026
```

### `StdEnv/2023`
It uses GCC 12.3.0, Intel 2023.1, and Open MPI 4.1.5 as defaults.

To activate this environment, use the command
```bash
module load StdEnv/2023
```

#### Performance improvements
The minimum CPU instruction set supported by this environment is AVX2, or more generally, `x86-64-v3`. Even the compatibility layer which provides basic Linux commands is compiled with optimisations for this instruction set.

#### Changes of default modules
GCC becomes the default compiler, instead of Intel. We compile with Intel only software which have been known to offer better performance using Intel. CUDA becomes an add-on to OpenMPI, rather than the other way around, i.e. CUDA-aware MPI is loaded at run time if CUDA is loaded. This allows to share a lot of MPI libraries across CUDA and non-CUDA branches.

The following core modules have seen their default version upgraded:
*   GCC 9.3 => GCC 12.3
*   OpenMPI 4.0.3 => OpenMPI 4.1.5
*   Intel compilers 2020 => 2023
*   Intel MKL 2020 => Flexiblas 3.3.1 (with MKL 2023 or BLIS 0.9.0)
*   CUDA 11 => CUDA 12

### `StdEnv/2020`
!!! warning "Deprecated"
    This environment is no longer supported on newer systems, although cpu-only software will run fine.

This is the third version of our software environment which became the default in April 2021. It uses GCC 9.3.0, Intel 2020.1, and Open MPI 4.0.3 as defaults.

To activate this environment, use the command
```bash
module load StdEnv/2020
```

#### Performance improvements
Binaries compiled with the Intel compiler now automatically support both AVX2 and AVX512 instruction sets. In technical terms, we call them *multi-architecture binaries*, also known as [fat binaries](https://en.wikipedia.org/wiki/Fat_binary). This means that when running on a cluster such as Cedar and Graham which has multiple generations of processors, you don't have to manually load one of the `arch` modules if you use software packages generated by the Intel compiler.

Many software packages which were previously installed either with GCC or with Intel are now installed at a lower level of the software hierarchy, which makes the same module visible, irrespective of which compiler is loaded. For example, this is the case for many bioinformatics software packages as well as the [R](../software/r.md) modules, which previously required loading the `gcc` module. This could be done because we introduced optimisations specific to CPU architectures at a level of the software hierarchy lower than the compiler level.

We also installed a more recent version of the [GNU C Library](https://en.wikipedia.org/wiki/GNU_C_Library), which introduces optimisations in some mathematical functions. This has increased the requirement on the version of the Linux Kernel (see below).

#### Change in the compatibility layer
Another enhancement for the 2020 release was a change in tools for our compatibility layer. The compatibility layer is between the operating system and all other software packages. This layer is designed to ensure that compilers and scientific applications will work whether they run on CentOS, Ubuntu, or Fedora. For the 2016.4 and 2018.3 versions, we used the [Nix package manager](https://en.wikipedia.org/wiki/Nix_package_manager), while for the 2020 version, we used [Gentoo Prefix](https://wiki.gentoo.org/wiki/Project:Prefix).

#### Change in kernel requirement
Versions 2016.4 and 2018.3 required a Linux kernel version 2.6.32 or more recent. This supported CentOS versions starting at CentOS 6. With the 2020 version, we require a Linux kernel 3.10 or better. This means it no longer supports CentOS 6, but requires CentOS 7 instead. Other distributions usually have kernels which are much more recent, so you probably don't need to change your distribution if you are using this standard environment on something other than CentOS.

#### Module extensions
With the 2020 environment, we started installing more Python extensions inside of their corresponding core modules. For example, we installed `PyQt5` inside of the `qt/5.12.8` module so that it supports multiple versions of Python. The module system has also been adjusted so you can find such extensions. For example, if you run
```bash
module spider pyqt5
```
it will tell you that you can get this by loading the `qt/5.12.8` module.

### `StdEnv/2018.3`
!!! warning "Deprecated"
    This environment is no longer supported.

This is the second version of our software environment. It was released in 2018 with the deployment of [Béluga](../clusters/béluga.md), and shortly after the deployment of [Niagara](../clusters/national_systems.md). Defaults were upgraded to GCC 7.3.0, Intel 2018.3, and Open MPI 3.1.2. This is the first version to support AVX512 instructions.

To activate this environment, use the command
```bash
module load StdEnv/2018.3
```

### `StdEnv/2016.4`
!!! warning "Deprecated"
    This environment is no longer supported.

This is the initial version of our software environment released in 2016 with the deployment of [Cedar](../clusters/cedar.md) and [Graham](../clusters/graham.md). It features GCC 5.4.0 and Intel 2016.4 as default compilers, and Open MPI 2.1.1 as its default implementation of MPI. Most of the software compiled with this environment does not support AVX512 instructions provided by the Skylake processors on [Béluga](../clusters/béluga.md), [Niagara](../clusters/national_systems.md), as well as on the most recent additions to Cedar and Graham.

To activate this environment, use the command
```bash
module load StdEnv/2016.4