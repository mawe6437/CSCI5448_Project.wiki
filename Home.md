# Hyper Converged Infrastructure

## Introduction

As various IT systems become more complex and diverse, issues with budget and compatibility have driven a new type of infrastructure in the past few years. Traditional IT infrastructure meant various types of hardware and software, requiring management of each type and sometimes leading to complicated support and interoperability issues. One solution to streamline this issiue is HCI, or Hyper-Converged Infrastructure. Hyper-Converged Infrastructure is "a software-centric architecture that tightly integrates compute, storage and virtualization resources in a single system that usually consists of x86 hardware."[1] The intent is that the various resources can all be managed through a single interface and tool set, making it much easier for IT/DevOps to handle.

## Converged vs. Hyper Converged

The leap from traditional data centers to HCI did not occur without an intermediate technology.  Converged Infrastructure was the first step towards a unified hardware/software solution for IT/DevOps. CI "brings the four core aspects of a data center -- compute, storage, networking and server virtualization -- into a single chassis."[2] HCI took this a step further by utilizing "tighter integration between more components through software."[2] HCI can be seen as a natural evolution towards a fully converged infrastructure, a unified data center that removes the limitations of traditional silos. 

## Benefits & Drawbacks

A main benefit of HCI is ease of management of resources for IT/DevOps. HCI systems are designed to be easy to install, and compatibility within all the components is guaranteed.

Scalability is another factor as well.  In the past storage and compute resources did not scale particularly well, requiring companies to purchase entire new systems or migrate older systems into something bigger and faster, which caused downtime and lost productivity.  HCI is designed with scalability in mind via [clustering](http://searchstorage.techtarget.com/definition/storage-node); a system can be expanded by adding nodes, which are additional resources designed to work with the other nodes as a single system.

One of the main drawbacks is that since all the resources are so tightly coupled in HCI, adding just one type of additional resource (e.g. storage) would not be possible without adding the other resources as well.  In the past if more storage was needed, then the storage systems would be analyzed and options laid out to simply handle this without dealing with compute or other resource needs.  This provided more flexibility to IT/DevOps groups to micromanage budget allocations and resource needs.

## Future Considerations

HCI is a relatively new technology, but it is already being adopted by many companies through products from several vendors. Dell EMC, HP, Cisco, Lenovo and NetApp all currently have HCI products available, and it is viewed as an emerging market with considerable growth over the next decade. HCI continues to evolve along with the data center needs of companies, and will continue to supplant traditional data center technology going forward.

---
References
  1. http://searchconvergedinfrastructure.techtarget.com/definition/hyper-convergence
  2. http://searchvirtualdesktop.techtarget.com/feature/Comparing-converged-vs-hyper-converged-infrastructure
---
Author: Matt Weber (mawe6437@colorado.edu) 