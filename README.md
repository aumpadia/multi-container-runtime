# Multi-Container Runtime with Memory Monitoring

## Introduction
This project implements a basic container runtime in user space along with a Linux kernel module for monitoring memory usage. The aim is to understand how operating system concepts such as process isolation, scheduling, and memory management work in a practical system.

The runtime allows creating and managing lightweight containers, while the kernel module continuously tracks memory usage and enforces limits.

---

## Problem Statement
In systems running multiple applications, uncontrolled memory usage by one process can affect overall system performance and stability. There is a need for a mechanism to monitor and restrict memory usage at the process level.

This project addresses this by:
- Tracking memory usage of container processes
- Defining soft and hard memory limits
- Generating warnings when limits are exceeded
- Terminating processes that cross critical limits

---

## Features
- Lightweight container creation using Linux namespaces
- Custom runtime (engine) for container management
- Kernel module for memory monitoring
- Soft limit warning system
- Hard limit enforcement using process termination
- Support for multiple containers

---

## Project Structure
.
├── boilerplate/
│   ├── engine.c
│   ├── monitor.c
│   ├── monitor_ioctl.h
│   ├── Makefile
│   ├── cpu_hog.c
│   ├── memory_hog.c
│   └── io_pulse.c
├── README.md

---

## Build Instructions

cd boilerplate
make clean
make

This compiles:
- engine (runtime)
- workload programs
- kernel module (monitor.ko)

---

## Running the Project

1. Load the kernel module
sudo insmod monitor.ko

2. Start the supervisor
sudo ./engine supervisor ./rootfs-base

3. Run a container
sudo ./engine run c1 ./rootfs-base /cpu_hog

4. Check running processes
ps -ef | grep engine

5. Remove the module after use
sudo rmmod monitor

---

## Workloads
- cpu_hog: CPU-intensive workload
- memory_hog: gradually increases memory usage
- io_pulse: simulates I/O operations

---

## Observations
- Memory usage is monitored correctly
- Soft limit generates warning messages
- Hard limit terminates processes
- Containers run in an isolated environment

---

## Conclusion
This project demonstrates how operating system concepts can be used to build a simple container runtime with memory monitoring. It provides practical exposure to kernel modules, process management, and system-level programming.

---

## Notes
This is a simplified educational implementation and does not include all features of production container systems.
