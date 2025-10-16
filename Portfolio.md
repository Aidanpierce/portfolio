# Project Portfolio

## Introduction

If this looks familiar, I have a very similar version I sometimes
submit with my job applications. If you've seen that, you've seen this.

If you havent - enjoy!

## Document Management Web Application

*Full-Stack Development*  | Amgis | March 2025 - August 2025

### **Description**

 Created a custom, containerized large document management application to replace the existing MS Word system. 

### **Technical Overview**

* **Technologies** : Node, Express, React, Vite, Postgres, Yjs, Nginx, Docker 
* **Scope** : Architecting a document management system for large documents 

### **Key Features**

*  Multi-container Docker deployment using Nginx on Ubuntu 
*  RESTful APIs for container communication 
*  Real-time collaborative document editing with Yjs’ CRDT implementation 
*  Tree-like document section system for easy document navigation 
*  Automated external GraphQL query system for company design controls 
*  Design control viewing system for document section-related controls 
*  Enterprise-grade authentication system with Microsoft Entra 
*  Comprehensive backup functionality for version control and audit trails 
*  PDF export capability for FDA submissions and version viewing 
*  Dedicated PostgreSQL container for session storage 
*  Integrated image serving and management system 

### **Challenges & Solutions**

* **Challenge** : Implementing real-time collaboration without data conflicts 
* **Solution** : Leveraged Yjs CRDT technology to ensure conflict-free editing 
* **Challenge** : Securing sensitive data in containerized environment 
* **Solution** : Utilized Docker Secrets for robust sensitive data handling 

### **Impact & Results**

*  Successfully deployed production application for managing large-scale (45,000+ word) documents 
*  Achieved secure multi-user collaboration with <200ms loading speeds, down from >3,000ms loading speeds 
*  Implemented enterprise-level security standards meeting organizational requirements 

## **Security Vulnerability Assessment & Discovery**

*Web Application Security*  | Amgis | July 2025 

### **Description**

 Penetration testing on the Amgis drug library application led to vulnerability fixes which required validation, requiring reverse-engineering and documenting penetration test methods. 

### **Technical Overview**

* **Technologies** : Python Locust, Postman, AWS Boto3, cryptii.com, JWT.io 
* **Scope** : Testing vulnerability fixes on a drug library web application 

### **Key Features**

*  Verification of 9 cybersecurity vulnerability fixes 
*  Independent discovery of 4 further API vulnerabilities 
*  Rate limiting and authentication system testing 
*  AWS scope and permissions verification 
*  Documented comprehensive vulnerability test process 

### **Challenges & Solutions**

* **Challenge** : Unknown penetration test methods 
* **Solution** : Reverse-engineered penetration tests from descriptions of vulnerabilities 
* **Challenge** : Potentially destructive vulnerabilities in in-use app 
* **Solution** : Identified and documented likely vulnerabilities without executing potentially damaging tests

### **Impact & Results**

*  Validated fixes for all originally reported security vulnerabilities 
*  Identified and documented 4 additional confirmed vulnerabilities 
*  Identified 5 probable vulnerabilities requiring developer attention 

## **Wi-Fi Chipset Characterization and Analysis**

*Embedded Systems Engineering*  | Amgis | January 2025 - April 2025 

### **Description**

 The Amgis Infusion Device network ecosystem was undocumented, and required documentation and analysis for regulatory compliance. 

### **Technical Overview**

* **Tools** : Linux utilities (iw, kmod), monitored access point, BitBake 
* **Scope** : Reverse-engineering network ecosystem of an embedded device 

### **Key Features**

*  Wi-Fi and Bluetooth performance analysis and characterization 
*  Systematic documentation of device Wi-Fi and Bluetooth software sources 
*  Linux system analysis for device configuration discovery 

### **Challenges & Solutions**

* **Challenge** : Undocumented device network ecosystem 
* **Solution** : Used Linux tools, internet resources, and patience 
* **Challenge** : Tracing software origins for regulatory compliance 
* **Solution** : Agentic problem-solving and thorough analysis of resources 

### **Impact & Results**

*  Identified unknown system configuration of firmware and drivers and created concrete steps to improve configuration 
*  Traced complete dependency chain of device Wi-Fi and Bluetooth drivers and firmware from BitBake down to GitHub repositories 
*  Thoroughly documented protocol and performance capabilities of device 

## **Pharmaceutical Web Application Suite**

*Full-Stack Development*  | RIT | August 2024 - December 2024 

### **Description**

 An experimental, fast-paced course in enterprise software engineering presented a challenge and an opportunity to grow and excel in full stack application development. 

### **Technical Overview**

* **Technologies** : MongoDB, Express.js, React, Node.js, Apache, Ubuntu 
* **Scope** : Course project creating and deploying 10 interconnected full-stack applications with a team of 5 

### **Key Features**

*  Data analytics dashboard with interactive visualizations 
*  Custom data management system supporting CRUD operations 
*  Connected app ecosystem with shared data usage via RESTful APIs 
*  Automated deployment pipeline with custom build scripts 

### **Challenges & Solutions**

* **Challenge** : Ensuring consistent, fast deployment across applications 
* **Solution** : Developed a build script to automate the deployment process 
* **Challenge** : Coordinating consistent styling and workflow of 5 apps
* **Solution** : Shared solutions, reviewing peer work, constant collaboration

### **Impact & Results**

*  Successfully delivered 2 deployed applications (that I was personally responsible for) on schedule 
*  Streamlined deployment process, reducing deployment time from 30 minutes to 30 seconds 
*  Ended semester with 99% project grade and 97% course grade while balancing 8-hour/week Course Assistant role and full course load 
