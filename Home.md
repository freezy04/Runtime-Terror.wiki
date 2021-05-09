# Welcome to the Runtime-Terror wiki!

# *Packages are listed below in a hierarchical fashion and package is further explained*

**Package Description**

So far our App consists of 1 package, with its own specific task.Here is the package that our app have:  

   * com.example.mobidoc("activities")
   * com.example.mobidoc("Utilities")
 
# Class Summary
Classes within each package are in bold with short description:

* com.example.mobidoc("activities"):**Login_activity, Register, No_Internet, Dashboard,MainActivity** 
* com.example.mobidoc("Utilities"): **UserUtilities**

# Software Architecture

* Client-Server Architecture Model *

The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters called clients. Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs, which share their resources with clients. A client usually does not share any of its resources, but it requests content or service from a server. Clients, therefore, initiate communication sessions with servers, which await incoming requests.

The "client-server" characteristic describes the relationship of cooperating programs in an application. The server component provides a function or service to one or many clients, which initiate requests for such services. Servers are classified by the services they provide. For example, a web server serves web pages and a file server serves computer files. A shared resource may be any of the server computer's software and electronic components, from programs and data to processors and storage devices. The sharing of resources of a server constitutes a service.

Whether a computer is a client, a server, or both, is determined by the nature of the application that requires the service functions. For example, a single computer can run a web server and file server software at the same time to serve different data to clients making different kinds of requests. The client software can also communicate with server software within the same computer. Communication between servers, such as synchronizing data, is sometimes called inter-server or server-to-server communication.

In the client-server model, the server is often designed to operate as a centralized system that serves many clients. The computing power, memory and storage requirements of a server must be scaled appropriately to the expected workload. Load-balancing and failover systems are often employed to scale the server beyond a single physical machine. 

The following are typical features of a client/server application:

1. A client program can request services from multiple server programs
2. A client program does not need to be aware of the actual subprograms that provide a service
3. Multiple subprograms can work together to provide the service
4. Multiple client programs can request services from a single server program
5. A server program can provide multiple services
6. Typically, the server program runs on a machine that is remote from the machine running the client program
