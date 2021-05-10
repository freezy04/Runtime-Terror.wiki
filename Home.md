# Welcome to the Runtime-Terror wiki!

# *Packages are listed below in a hierarchical fashion and package is explained further*

**Package Description**

So far our App consists of several packages , with its own specific task . The packages include :  

   * com.example.mobidoc("activities")
   * com.example.mobidoc("Utilities")
   * com.example.mobidoc.ui
   * com.example.mobidoc.ui.registration
   * com.example.mobidoc.ui.login
   * com.example.mobidoc.ui.dashbaords
   * com.example.mobidoc.ui.profiles
   * com.example.mobidoc.Appointments
   * com.example.mobidoc.adapters
   * com.example.mobidoc.models
 
# Class Summary
Classes within each package are in bold with a short description:

### **com.example.mobidoc.ui**:

* MainActivity:
  * This Activity provides a simple, clean navigation facet allowing the user to either register as a doctor or register as a patient and also provides a 
    link to login given value credentials.

* No_internet:
  * This is a simple activity that notifies the user that their internet is not connected, this application is highly dependant on receiving information 
    from a centralized database to provide functionalities for the user.

* SplashActivty:
  * This activity is a UI technique that greets the user and displays our logo and app name to the user. 

### **com.example.mobidoc.ui.registration**:

* DoctorRegisterActivity:
  * This activity allows for a doctor to register with various details such as experience, qualifications, and what the doctor specializes in. The doctor 
    is also given the opportunity to log in if they have already registered.

* PatientRegisterActivityOne:
  * The Patient Register Activity 1 initially captures the basic metadata of a given patient and then prompts the user to another activity whereby more 
    information will be captured. 

* PatientRegisterActivityTwo:
  * The Patient Register Activity 2 initially captures more sensitive information about the patient such as disease history and other relevant 
    information.

### **com.example.mobidoc.ui.login**:

* Login Activity:
  * This provides an interface and functionality to allow the user to log into the app using their respective valid credentials.
  * If the user forgets their details they are given the option to reset the password.
  * If the user doesn't have an account, they are given the option to create an account. 

### **com.example.mobidoc.ui.dashboard**:

* Doctor_Dashbaord:
  * The Doctor dashboard is a visual display of all of our data. While it can be used in all kinds of different ways, its primary intention is to provide information at-a-glance. It contains links to various aspects such as profile, appointment appointments, and viewing, etc...

* Patient_Dashbaord:
  * The Patient dashboard is a visual display of all of our data. While it can be used in all kinds of different ways, its primary intention is to provide information at-a-glance. It contains links to various aspects such as profile, appointment booking, and viewing, etc ...

## **com.example.mobidoc.io.profiles**:

* Doctor_ProfileActivity:
  * This activity is used to store the description of the characteristics of a person. It contains all the features elements the doctor registered with and filled in, and displays it in a user-friendly style. Fields such as name, surname, specialty, qualifications, etc ...  

* Patient_ProfileActivty:
  * This activity is used to store the description of the characteristics of a person. It contains all the features elements the patient registered with and filled in, and displays it in a user-friendly style. Fields such as name, surname, gender, allergies, disease history, etc ... 

* Doctor_EditProfile:
  * This activity gives the user the ability to edit certain elements of the data stored in the real-time database garnering a sense that the information can be continually be updated provided it necessary. 

* Patient_EditProfile:
  * This activity gives the user the ability to edit certain elements of the data stored in the real-time database garnering a sense that the information can be continually be updated provided it necessary. 

### **com.example.mobidoc.ui.Appointment**:

* Bookings:
  * This activity provides an interface for the patient to book an appointment with their respective doctor.

* Doctor_List:
  * This activity provides the user with a list of doctors, the patient can select the doctor of their choice and book an appointment.

* DoctorConfirmAppointmentResults: 
  * This provides an interface for the doctor, once selecting which patient to view, the doctor is able to reject or accept the appointment booking.

* DoctorViewPendingAppointmentsActivity:
  * This provides an interface for the doctor to view the patient that has sent a request for a consultation with the doctor, it shows the date-time and reason for consultation for the doctors' perusal.

* Patient_Doctor_List:
  * This activity provides an interface for the patient to see the available doctors and book a consultation with the doctor.

* PatientViewAppointmentActivity:
  * This activity provides an interface for the Patient to view all the pending appointments. Appointments that are accepted are emphasized. Reject appointments are met with reason by the doctor and are emphasized differently.

### **com.example.mobidoc.models:**

* Appointment:
  * This provides a class to contain all the relevant information about the Appointments that have been booked for use within the application.

* BookedAppointmentList:
  * This provides a class to contain all the relevant information about the BookedAppointments that have been booked for use within the application.

* Doctor:
  * This provides a class to contain all the relevant information about the Doctor that has been booked for use within the application.

* DoctorList:
  * This provides a class to contain all the relevant information about the DoctorList that has been booked for use within the application.

* Patient:
  * This provides a class to contain all the relevant information about the Patient that has been booked for use within the application.

* User:
  * This provides a class to contain all the relevant information about the User that has been booked for use within the application.


### **com.example.mobidoc.adapters**:

* adapterAppointment:
  * This provides an adapter for the Appointments to better manipulate and store the data more effectively. This provides the developers with a better method of extracting data from the database and presenting it to the user. 

* ApapterAppointmentList:
  * This provides an adapter for the AppointmentsList to better manipulate and store the data more effectively. This provides the developers with a better method of extracting data from the database and presenting it to the user. 

* adapterPatient:
  * This provides an adapter for the Patients to better manipulate and store the data more effectively. This provides the developers with a better method of extracting data from the database and presenting it to the user. 


# Software Architecture

## Client-Server Architecture Model

The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters called clients. Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs, which share their resources with clients. A client usually does not share any of its resources, but it requests content or service from a server. Clients, therefore, initiate communication sessions with servers, which await incoming requests.

The "client-server" characteristic describes the relationship of cooperating programs in an application. The server component provides a function or service to one or many clients, which initiate requests for such services. Servers are classified by the services they provide. For example, a web server serves web pages and a file server serves computer files. A shared resource may be any of the server computer's software and electronic components, from programs and data to processors and storage devices. The sharing of resources of a server constitutes a service.

Whether a computer is a client, a server, or both, is determined by the nature of the application that requires the service functions. For example, a single computer can run a web server and file server software at the same time to serve different data to clients making different kinds of requests. The client software can also communicate with server software within the same computer. Communication between servers, such as synchronizing data, is sometimes called inter-server or server-to-server communication.

In the client-server model, the server is often designed to operate as a centralized system that serves many clients. The computing power, memory, and storage requirements of a server must be scaled appropriately to the expected workload. Load-balancing and failover systems are often employed to scale the server beyond a single physical machine. 

The following are typical features of a client/server application:

1. A client program can request services from multiple server programs
2. A client program does not need to be aware of the actual subprograms that provide a service
3. Multiple subprograms can work together to provide the service
4. Multiple client programs can request services from a single server program
5. A server program can provide multiple services
6. Typically, the server program runs on a machine that is remote from the machine running the client program
