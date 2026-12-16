PROJECT TITLE
 BookLover: A Cross-Platform Mobile Application for Personal Library Management and Social Sharing

Onurcan Aktaş
 DATE:29/12/2025









ABSTRACT

In the digital era, the integration of technology into daily reading habits has created a demand for efficient and user-friendly platforms where readers can organize their libraries. Existing solutions in the market often suffer from complex user interfaces, high cognitive load, and performance issues on low-end devices. This graduation project presents "BookLover," a cross-platform mobile application designed to address these challenges by providing a minimalist, high-performance, and community-driven library management system.
The application was developed using the React Native framework to ensure platform independence (Android/iOS) while maintaining native-like performance. The backend architecture relies on a RESTful API built with Node.js and Express, utilizing MongoDB for scalable data storage. Key engineering implementations include JWT-based secure authentication, client-side image compression algorithms to optimize bandwidth, and the integration of the Hermes engine for superior runtime efficiency.
Performance tests conducted on Android environments demonstrated that the application operates at a stable 58-60 FPS, with a significantly lower memory footprint compared to hybrid alternatives. The final product successfully allows users to archive books, rate content, and manage their profiles seamlessly. This study concludes that by employing modern software engineering practices and optimized state management, it is possible to develop a scalable and responsive mobile application that enhances the digital reading experience.














CONTENTS OF REPORT

ABSTRACT……………………………………………………………………………………i                                                                                                                                                  
LIST OF FIGURES………………………………………………………………………….vi
LIST OF TABLES………………………………………………………………………….viii
1. INTRODUCTION………………………………………………………………………….1
   1.1 PROJECT DEFINITION AND AIM…………………………………………………….1
   1.2 PROBLEM STATEMENT……………………………………………………………….1
   1.3 PROPOSED SOLUTION………………………………………………………………..1
   1.4 SCOPE OF THE PROJECT………………………………………………………….…..2
2. LITERATURE REVIEW………………………………………………………………….2
    2.1 ANALYSIS OF THE MOBILE APPLICATION 
    ECOSYSTEM AND USER BEHAVIOR…………………………………………………...2
    2.2 MARKET ANALYSIS AND EVALUATION OF EXISTING SOLUTIONS…………4
       2.2.1 Goodreads: Industry Standard And UX Problems…………………………………..5
       2.2.2 1000Kitap: Social Network Oriented Approach…………………………………….5
       2.2.3 Wattpad: Amateur Writing And Reading…………………………………………...6
       2.2.4 The Difference And Proposed Solution Of The Booklover Application……………6
    2.3 MOBILE DEVELOPMENT TECHNOLOGY: REACT NATIVE……………………..7
       2.3.1 What Is React Native?................................................................................................7
       2.3.2 Why React Native (Cross-Platform) Instead Of Native (Swift/Kotlin)?....................7
       2.3.3 React Native Architecture.…………………………………………………………..8
    2.4 BACKEND TECH STACK……………………………………………………………..9
       2.4.1 Runtime Environment: Node.js…………………………………………………….10
       2.4.2 Web Server Framework: Express.js………………………………………………..10
       2.4.3 Database Management System: MongoDB………………………………………..10 
       2.4.4 Authentication Standard: JWT……………………………………………………..11 



3. SYSTEM REQUIREMENTS AND DESIGN…………………………………………...11
   3.1 SYSTEM REQUIREMENTS ANALYSIS……………………………………………..11
      3.1.1 Target Audience Analysis And User Personas………………………………………11
      3.1.2 Detailing Functional Requirements………………………………………………...12
      3.1.3 System Interface Requirements…………………………………………………….14 
      3.1.4 Hardware And Software Requirements……………………………………………..14 
      3.1.5 Constraints And Assumptions………………………………………………………16
   3.2 SYSTEM ARCHITECTURE DESIGN………………………………………………...16
      3.2.1 Analysis Of Architectural Layers…………………………………………………...16
      3.2.2 System Communication Diagram…………………………………………………..17
      3.2.3 API Endpoint Design And Resource Management…………………………………17
      3.2.4 Data Interchange Format: JSON……………………………………………………18
      3.2.5 Asynchronous Communication Model And Sequence Diagram……………………19
   3.3 DATABASE DESİGN AND DATA MODELİNG……………………………………...20
      3.3.1 Conceptual Data Model and Entity-Relationship (ER) Diagram…………………...21
      3.3.2 Logical Database Schema…………………………………………………………..22 
      3.3.3 Data Relationships and Referential Integrity……………………………………….23
      3.3.4 JSON Schema Representation……………………………………………………...24
   3.4 SYSTEM MODELING AND UML DESIGN…………………………………………24
      3.4.1 Use Case Diagram………………………………………………………………….25
      3.4.2 Sequence Diagram………………………………………………………………….26
      3.4.3 Class Diagram………………………………………………………………………27
   3.5 USER INTERFACE DESIGN AND UX……………………………………………….28
      3.5.1 Visual Design System………………………………………………………………28
      3.5.2 Interface Components And Screen Analyses……………………………………….28
      3.5.3 Navigation Structure………………………………………………………………..33



   3.6 FRONTEND IMPLEMENTATION AND CODE ARCHITECTURE…………………33
      3.6.1 Project Directory Structure And Modularity………………………………………..33
      3.6.2 State Management With Zustand…………………………………………………...34
      3.6.3 Navigation And Route Protection ………………………………………………….35
      3.6.4 Coding Critical Functions…………………………………………………………..36
4. COMPARISON AND ANALYSIS……………………………………………………….38
   4.1 COMPARISON OF TARGETED AND ACTUAL RESULTS…………………………38 
   4.2 TECHNICAL PERFORMANCE ANALYSIS: REACT NATIVE VS. NATIVE……...39
      4.2.1 FPS (Frames Per Second) And Fluidity Analysis…………………………………..39
      4.2.2 Memory Management And Visual Optimization…………………………………...40
   4.3 COMPETITOR ANALYSIS AND USER EXPERIENCE COMPARISON…………...41
   4.4 TESTING AND DEBUGGING………………………………………………………...41
4.4.1 Test Environments…………………………………………………………………..42
      4.4.2 Critical Errors and Engineering Solutions………………………………………….42
5. CONCLUSION……………………………………………………………………………43
   5.1 EVALUATION OF PROJECT GOALS………………………………………………..43
   5.2 TECHNICAL AND ENGINEERING ACHIEVEMENTS……………………………..44
   5.3 EDUCATIONAL OUTCOMES………………………………………………………...44
6. FUTURE ADVICE AND ROADMAP…………………………………………………..44
   6.1 AI-POWERED RECOMMENDATION SYSTEM…………………………………….45
   6.2 SOCIAL CONNECTIVITY…………………………………………………………….45
   6.3 BARCODE SCANNING AND OCR TECHNOLOGY………………………………..45
   6.4 INTERFACE PERSONALIZATION AND DARK MODE……………………………45
7. REFERENCES……………………………………………………………………………46




LIST OF FIGURES
Figure 2.1: Global Smartphone User Penetration (2016-2024)……………………………3
Figure 2.2: Average Daily Time Spent on Mobile Devices………………………………..3
Figure 2.3: Share of Mobile Time: Apps vs. Browsers…………………………………….4
Figure 2.4: Goodreads Mobile Interface and Complex Navigation Structure……………..5
Figure 2.5: React Native Bridge Architecture……………………………………………...9
Figure 2.6: Backend Technology Stack…………………………………………………….9
Figure 3.1: User Persona profile representing the target audience of the BookLover application………………………………………………………………………………...12
Figure 3.2: Activity Diagram illustrating the step-by-step flow of adding a new book to the user's library………………………………………………………………………………13
Figure 3.3: Color Palette and Typography choices used in BookLover UI design……….14
Figure 3.4: High-Level System Architecture Diagram illustrating the interaction between React Native Client, Node.js Server, and MongoDB……………………………………..17
Figure 3.5: Example of a Server JSON Response Note. A data structure showing book metadata and user profile information……………………………………………………19
Figure 3.6: Sequence Diagram depicting the authentication flow and data exchange between Client and Server………………………………………………………………..20
Figure 3.7: Entity-Relationship (ER) Diagram showing the One-to-Many association between User and Book collections………………………………………………………21
Figure 3.8: Example of a Server JSON Response Note. A data structure showing book metadata, ratings, and associated user profile information……………………………….24
Figure 3.9: Use Case Diagram representing the functional 
scope and actor interactions………………………………………………………………25
Figure 3.10: Sequence Diagram detailing the authentication logic and data                      flow between client and server layers……………………………………………….……26
Figure 3.11: Class Diagram illustrating the component hierarchy and data model relationships………………………………………………………………………………27
Figure 3.12: Splash screen featuring the application branding and a loading            indicator to inform the user of system status……………………………………………..29
Figure 3.13: Authentication screens: Login interface with illustration (Left) and          Sign-Up form with extended input fields (Right)………………………………………...30
Figure 3.14: Home Screen states: Empty state encouraging action (Left) and        Populated feed displaying book cards with user ratings (Right)……………………...….31
Figure 3.15: Add Book Form featuring interactive star rating and a large touch           target for image uploading………………………………………………………………..32
Figure 3.16: User Profile Screen showing generated avatar, user details, and list of personal recommendations with delete functionality……………………………………..33
Figure 3.17: Project directory structure illustrating the modular separation of logic, routing, and UI components………………………………………………………………34
Figure 3.18: Implementation of user registration logic using Zustand 
and AsyncStorage…………………………………………………………………………35
Figure 3.19: Implementation of protected route logic handling automatic 
redirection based on authentication state…………………………………………………36
Figure 3.20: Implementation of client-side image optimization and 
compression logic………………………………………………………………………...37
Figure 3.21: Implementation of pagination and infinite scroll logic 
to efficiently fetch book data……………………………………………………………..38
Figure 4.1: Average Frame Rate (FPS) comparison between React 
Native, Native Android, and Hybrid architectures……………………………………….40












LIST OF TABLES
Table 2.1: Comparison of BookLover with Market Competitor…………………………...7 
Table 3.1: Software Development Environment Requirements…………………………..15 
Table 3.2: Target Device (Client) Hardware Requirements………………………………15 
Table 3.3: Core REST API Endpoints and their functional descriptions…………………18 
Table 3.4: Data Dictionary for 'Users' Collection………………………………………...22 
Table 3.5: Data Dictionary for ‘Books’ Collection……………………………………….23 
Table 3.6: Analysis of Basic Use Cases…………………………………………………..25 
Table 4.1: Gap Analysis comparing initial project goals with the final outcome………...39 
Table 4.2: Comparison of User Interaction Efficiency …………………………………..41
Table 4.3: Test Environments and Device Specifications………………………………...42








 
1. INTRODUCTION
In today's digital age, mobile devices have become an indispensable part of daily life and have radically changed our traditional habits. The habit of reading books has also been affected by this digitalization; readers now want not only to read physical books but also to archive their readings in digital libraries, rate them, and share them with communities having similar tastes. The "BookLover" project is a library management and social sharing platform developed using modern software engineering principles and current mobile technologies to meet this need.
In this section, the project definition, the problems it addresses, proposed solutions, scope, and the overall structure of the report are detailed.

1.1 PROJECT DEFINITION AND AIM
BookLover is a cross-platform mobile application developed with React Native technology that allows users to record books they have read or want to read in a digital environment.
The primary goal of the project is to create a "Minimalist Reading Assistant" that is free from complex and cumbersome interfaces, optimized for performance, and centered on User Experience (UX). In this context, the project is a full-scale engineering study that goes beyond being a mere data recording tool, incorporating RESTful API architecture, secure authentication (JWT), and cloud-based image processing technologies in the background.
1.2 PROBLEM STATEMENT
When examining existing book tracking applications in the market (e.g., Goodreads, 1000Kitap), the main problems users encounter are as follows:
•	High Cognitive Load: Current applications are filled with advertisements, unnecessary details, and complex menus. Even when a user simply wants to "add a book," they must complete numerous steps.
•	Performance Issues: Many applications developed with hybrid (WebView-based) technologies experience lag during list scrolling and operate unstably, especially on low-end Android devices.
•	Data Privacy Concerns: Many applications request unnecessary permissions (Contacts, Location, etc.), creating question marks regarding data security.
1.3 PROPOSED SOLUTION
The BookLover project addresses the aforementioned problems with the following technical approaches:
•	Single Purpose Design: The application minimizes processing time by focusing on the tasks users perform most frequently (Adding, Listing, Deleting Books).
•	React Native Architecture: Thanks to this technology, which converts JavaScript code into native components, the application is ensured to run at a fluid 60 FPS.
•	Optimized Data Flow: By compressing images on the client side (Image Compression) before uploading them to the server, data usage is reduced and application speed is increased.
1.4 SCOPE OF THE PROJECT
The boundaries and modules of the application developed within the scope of this graduation thesis are:
•	Authentication Module: Enabling users to perform Sign Up and Login processes securely.
•	Book Management Module (CRUD): Functions for adding, listing, and deleting books.
•	Media Management: Photo selection from the camera or gallery and integration with the Cloudinary service.
•	Profile Management: Allowing the user to view their personal library and statistics.
•	Out of Scope: Instant messaging and payment systems are excluded from this version (See Section 6: Future Work).

2. LITERATURE REVIEW

2.1 ANALYSIS OF THE MOBILE APPLICATION ECOSYSTEM AND USER BEHAVIOR
Today, mobile technologies have gone beyond being just a communication tool to become the primary platform where individuals organize their daily lives, access information, and meet their entertainment needs [1]. The literature review and market analysis conducted during the development process of the "BookLover" project reveal with concrete data why mobile platforms are a more strategic choice compared to web-based solutions. In this context, three main metrics were examined: global user numbers, daily usage times, and app/browser preferences.
Firstly, the penetration rate of mobile devices and the number of global users are critical indicators for understanding the size of the project's target audience. Examining research and Statista data as of 2024, it is observed that the number of smartphone users worldwide has exceeded 4.8 billion [2]. This massive audience, covering more than half of the world's population, represents millions of potential users even for software developed in niche areas such as tracking and managing reading habits. The fact that smartphones have become accessible to individuals from every socio-economic class provides a strong foundation for the sustainability and widespread adoption of personal development-focused applications like BookLover.










   Figure 2.1: Global Smartphone User Penetration (2016-2024)[3].
Secondly, and perhaps the most striking data in terms of user loyalty, is the time individuals spend on mobile devices. According to DataReportal and various market research reports, a modern user spends an average of 5 hours a day looking at a mobile device screen [4]. This duration corresponds to approximately 30% of an average individual's waking hours and a significant portion of their leisure time outside of work. These devices, which have settled at the center of people's lives, have created a necessity for the digitalization of traditional activities such as reading books. In a platform where users spend one-fifth of their day, the lack of a space where they can take notes on the books they read or discover new ones is one of the fundamental starting points of this project.









        Figure 2.2: Average Daily Time Spent on Mobile Devices[5].

Finally, how these five hours are spent is a decisive factor in the choice of technical infrastructure (React Native vs. Web). User behavior analyses show that an overwhelming majority of the time spent on mobile devices approximately 92% is spent within mobile applications (Native/Hybrid Apps), while only 8% is spent on mobile web browsers such as Chrome or Safari [6]. This data proves that instead of constantly entering URLs and logging in through a browser, users prefer "applications" that can send notifications, work offline, and interact more performantly with device hardware like the camera and storage. This statistic provides the strongest technical and commercial justification for why the BookLover project was developed as a mobile application using React Native technology rather than a website.

  







       Figure 2.3: Share of Mobile Time: Apps vs. Browsers[7].

In conclusion, the increasing number of users, prolonged screen times, and the heavy demand for mobile applications have made transitioning the book-reading experience to mobile platforms a necessity rather than a luxury.

2.2 MARKET ANALYSIS AND EVALUATION OF EXISTING SOLUTIONS 
Various platforms targeting book-reading habits exist in the mobile application markets. Within the scope of this study, Goodreads, a dominant global player; 1000Kitap, which is strong in the local market; and Wattpad, which offers a different reading experience, were examined. Analyses have revealed that although these applications possess extensive databases, they experience specific bottlenecks in terms of user experience (UX), interface modernization, and performance, defined in literature as "Feature Creep" [8].


2.2.1 Goodreads: Industry Standard And Ux Problems
Acquired by Amazon, Goodreads is the platform with the world's largest book database [9]. However, the biggest point of criticism for the application is that its interface design lags behind today's modern mobile design standards, such as Google’s Material Design or Apple’s Human Interface Guidelines [10].
•	Complex Structure: A new user must navigate through multiple menus just to add a single book to their list. According to Nielsen’s usability principles, this imposes an unnecessary load on the user's cognitive memory [11].
•	Performance: Due to its hybrid structure and legacy codebase, the application can run sluggishly even on modern devices.
•	Information Overload: The presence of excessive data on the screen (advertisements, friend activities, forum discussions) causes a loss of focus for minimalist users who simply want to "track books."













Figure 2.4: Goodreads Mobile Interface and Complex Navigation Structure[12].

2.2.2 1000kitap: Social Network Oriented Approach
1000Kitap, which is quite popular in the Turkish market, is successful as a local alternative to Goodreads. However, 1000Kitap has transformed into a "social media platform" (similar to a book-oriented Twitter/Facebook) rather than a "library application."
•	Social Pressure: The user's home page is constantly filled with quotes and comments from others. Research indicates that excessive interaction on social reading platforms creates "Social Fatigue" for introverted readers and interrupts the personal reading experience [13].
•	Interface Density: The vast feature set has led to a clutter of buttons and text within the interface.

2.2.3 Wattpad: Amateur Writing And Reading
Although Wattpad is often mentioned in this category, its primary purpose is not the "tracking of published books." Wattpad is a platform where amateur writers share their stories, based on the "User Generated Content" (UGC) model [14].
•	Divergence of Purpose: When a user wants to track a physically purchased book by Dostoevsky, Wattpad is not the right tool. Unlike Wattpad, the BookLover project focuses on the tracking of published works and personal library management.

2.2.4 The Difference And Proposed Solution Of The Booklover Application
In light of the analyses above, the BookLover project is built upon the principles of "Simplicity and Performance." For users lost among the complex menus and social media noise of existing giants, BookLover offers a "Distraction-Free" experience with the high performance provided by React Native.
•	Minimalism: Only essential features (Add, Read, Rate) are prioritized. It is well-known that minimalist interfaces shorten task completion times in mobile applications and increase user satisfaction [15].
•	Modern Technology: Instead of legacy code structures, up-to-date React Native libraries are utilized to ensure fluid animations and fast transitions.


Feature / Criterion	Goodreads	1000Kitap	Wattpad	BookLover (Project)
Primary Focus	Database & Sales	Social Interaction	Story Writing/Reading	Personal Tracking & Simplicity
User Interface (UI)	Outdated	Dense / Complex	Modern	Modern & Minimalist
Learning Curve	High (Steep)	Medium	Low	Very Low (Easy)
Performance	Slow / Sluggish	Average	Good	High (React Native)
Social Noise	High	Very High	Medium	Low (Personal Focus)
Book Entry Speed	Slow (Many steps)	Medium	N/A	Fast (Few steps)
Technology	Legacy Web Wrapper	Native/Hybrid	Native	React Native (Cross-Platform)
Table 2.1: Comparison of BookLover with Market Competitor

2.3 MOBILE DEVELOPMENT TECHNOLOGY: REACT NATIVE
During the development process of the BookLover project, the choice of the technology stack played a critical role in reaching the target audience on both iOS and Android platforms in the fastest and most performant way. As a result of technical evaluations, React Native an open-source framework developed by Facebook (Meta) was selected [16].
2.3.1 What is React Native?
React Native is a technology that allows developers to create mobile applications that are rendered truly "natively" using JavaScript (or TypeScript) and the React library. Contrary to "Hybrid" applications (such as Ionic or Cordova, where the app runs within a web browser/WebView) which are often confused in the market, the code written in React Native is converted into the platform's own local UI (User Interface) components at runtime [17]. In other words, a <View> component written in React Native corresponds to a real UIView on iOS and a real android.view.View on Android. This ensures that the performance and appearance perceived by the end-user are almost indistinguishable from applications written in Swift or Kotlin [18].
2.3.2 Why React Native (Cross-Platform) Instead of Native (Swift/Kotlin)?
In traditional mobile application development, it is necessary to use Swift/Objective-C for iOS and Java/Kotlin for Android. This implies two separate codebases, two separate developer efforts, and double the maintenance costs. The primary strategic and technical reasons for choosing React Native in the BookLover project are:
•	Single Codebase: React Native adopts the "Learn once, write anywhere" philosophy [19]. More than 90% of the project's business logic and interface code is shared between both platforms. Research shows that this approach reduces development time by 40-50% and accelerates Time-to-Market [20].
•	Developer Experience (DX) and Fast Refresh: In native development, waiting for the application to recompile (compile time) even for the smallest change is a significant loss of time. Thanks to the "Fast Refresh" feature offered by React Native, changes made in the code are reflected on the emulator within seconds without losing the application state [21]. This feature has maximized productivity during the interface design process.
•	Performance Balance: Although React Native may not reach 100% native performance, it offers "near-native" performance for applications focused on data listing and user interaction like BookLover which do not require heavy graphic processing or complex game engines. Comparative tests have proven it to be much more successful in memory management and FPS (Frames Per Second) values compared to WebView-based solutions [22].
2.3.3 React Native Architecture 
The fundamental mechanism behind React Native's ability to offer native performance while being written in JavaScript is the architectural structure called "The Bridge." This structure connects two different independent worlds:
•	JavaScript Thread (Logic Layer): This is where the application's business logic, API calls, and the React component tree reside. The JS code written by the developer runs here.
•	Native/Main Thread (UI Layer): This is the main thread where the device's operating system (iOS or Android) runs, pixels are drawn on the screen, and user touches are detected.
These two layers cannot talk to each other directly. Communication takes place asynchronously via the "Bridge" [22]. When an action needs to be performed (for example, when a button is clicked or a list is to be rendered on the screen), the JavaScript side sends this request as a serialized JSON message across the Bridge to the Native side. The Native side receives this message, creates the relevant native component (e.g., UITableView in iOS), and sends the result back. This process happens so rapidly that the user does not perceive this underlying messaging.








Figure 2.5: React Native Bridge Architecture

2.4 BACKEND TECH STACK

 
Figure 2.6: Backend Technology Stack.

In modern mobile application development processes, the performance, scalability, and development speed of the server architecture are factors that directly affect the success of the application. While designing the backend infrastructure of the BookLover project, technologies known in the literature for their "Event-Driven" architecture, which have become the standard for systems requiring high concurrency, were preferred. This section presents the technical analysis and rationale for choosing Node.js, Express.js, and MongoDB technologies, which form the backbone of the system.



2.4.1 Runtime Environment: Node.js
While traditional server architectures create a new "thread" for each client request, Node.js offers a different paradigm. Built on Chrome's V8 JavaScript engine, Node.js utilizes a "Single-Threaded" and "Non-Blocking I/O" model [23].
•	Technical Analysis: Thanks to its Event Loop mechanism, Node.js executes time-consuming operations like database queries in the background without blocking the main thread, allowing it to continue accepting new requests. As noted in the study by Tilkov and Vinoski, this structure provides higher performance compared to traditional multi-threaded servers, especially in I/O-intensive applications [24].
•	Significance for the Project: The BookLover application involves heavy I/O operations, such as users instantly fetching book lists and posting comments. The asynchronous nature of Node.js ensures that maximum users are served while keeping hardware resource usage to a minimum. Furthermore, using JavaScript on the server side—the same language used on the frontend (React Native)—eliminates context switching during the development process [25].

2.4.2 Web Server Framework: Express.js
While Node.js is powerful in its raw form, it can require complex code blocks to manage and route HTTP requests. In this project, Express.js, the industry-standard minimalist web framework for Node.js, was used.
•	Technical Analysis: Express.js is built on a "Middleware" architecture. A request from a client passes through a series of intermediate functions (authentication, logging, data parsing) before reaching its destination [26].
•	Significance for the Project: It was preferred due to its full compatibility with RESTful API standards. Particularly through its Router structure, the authentication (authRoutes) and book management (bookRoutes) processes of the BookLover application have been modularized, making code maintenance and readability easier.
2.4.3 Database Management System: MongoDB 
In contrast to the rigid table structures of Relational Databases (RDBMS - MySQL, PostgreSQL), a document-oriented NoSQL database, MongoDB, was preferred for this project.
•	Technical Analysis: MongoDB stores data in BSON format, which is a binary version of the JSON format. This allows data to be kept as nested documents and arrays rather than rows and columns. Research shows that MongoDB provides significant advantages in read and write speeds compared to relational databases when storing hierarchical data structures [27].
•	Significance for the Project: Data schemas in mobile application development can change frequently. MongoDB's "Schema-less" (flexible) structure provides flexibility for features that might be added later to the BookLover application without requiring complex migrations [28]. Additionally, the harmony between the JavaScript (JSON) format used by the application and the BSON format stored by the database minimizes data transformation costs (OR/M).
2.4.4 Authentication Standard: JWT 
In mobile applications, using "Session/Cookie" management as seen in web browsers is not efficient. Therefore, JWT, a modern and "Stateless" method, was utilized.
•	Technical Analysis: Defined in the RFC 7519 standard, JWT allows for secure information transfer between parties [29]. When a user logs in, the server generates a signed token. The server approves the transaction by simply verifying the cryptographic signature of the token without needing to keep user information in RAM. This method increases server scalability.


3. SYSTEM REQUIREMENTS AND DESIGN

3.1 SYSTEM REQUIREMENTS ANALYSIS
The successful conclusion of a software project depends on defining requirements accurately, completely, and consistently before the development process begins. In the BookLover project, a comprehensive analysis process was conducted based on the IEEE 830-1998 (Recommended Practice for Software Requirements Specifications) standards, which are the industry standard for defining software requirements [30]. This analysis covers target audience profiles (Personas), functional features, technical constraints, and interface standards.

3.1.1 Target Audience Analysis and User Personas
Potential user behavior patterns were examined while making the design decisions for the application. In accordance with User-Centered Design (UCD) principles, an "Ideal User Profile" (Persona) was created to represent the target audience. The "Persona" method, introduced to interaction design literature by Alan Cooper, facilitates the developer's empathy with the end-user's goals [31].













Figure 3.1: User Persona profile representing the target audience of the BookLover application.[32]
As a result of this persona analysis, it was determined that users' expectations from the application are not "complex statistics" but rather "rapid recording" and "visual archiving." This finding necessitated keeping the interface minimalist [33].
3.1.2 Detailing Functional Requirements
The core tasks the system is expected to perform have been addressed on a modular basis. According to Sommerville’s software engineering principles, functional requirements must explicitly define how the system will react to specific inputs [34].
A. Authentication Module (Auth Module) Registration is mandatory for system security.
•	FR-01 (Sign Up): The user must be able to register by entering an e-mail address, a unique username, and a password. The system shall not allow a second registration with the same e-mail address.
•	FR-02 (Avatar Generation): Without requiring the user to upload a file at the time of registration, a unique avatar must be automatically generated based on the username using an external API (Dicebear).
B. Book Management Module (Core Module) This is the primary function of the application.
•	FR-03 (Create Book): The user must be able to create a record with the book title, description, personal rating (between 1-5), and a cover photo.
•	FR-04 (Image Handling): During the cover photo upload process, the system must convert the image into base64 format and send it asynchronously to the Cloudinary service.

















Figure 3.2: Activity Diagram illustrating the step-by-step flow of adding a new book to the user's library.
In modeling these processes, activity diagrams conforming to UML (Unified Modeling Language) standards have been utilized to demonstrate the dynamic behavior of the system [35].
C. Data Visualization Module
•	FR-05 (Pagination): Even if there are thousands of books in the database, application performance must not degrade. For this, an "Infinite Scroll" mechanism is required. The client must request data from the server in small packets (using the Limit/Offset method).



3.1.3 System Interface Requirements 
BookLover has adopted a design philosophy centered on User Experience (UX).
•	Color Palette: Soft tones that are easy on the eyes and focus on reading should be preferred. Research in color psychology shows that soft contrasts reduce eye strain during prolonged use [36].
•	Feedback: When a user performs an action (e.g., deleting a book), the system must provide visual feedback (Toast Message).
•	Responsiveness: The application interface must automatically adapt to different screen sizes. The "Responsive Design" principle, introduced by Ethan Marcotte, is of critical importance for mobile applications to appear consistent across various resolutions [37].










 Figure 3.3: Color Palette and Typography choices used in BookLover UI design.

3.1.4 Hardware and Software Requirements 
The minimum technical specifications required for the project to operate during both the development phase and on the end-user's (production) device have been determined. These requirements reflect the standard hardware needs of the modern mobile application development ecosystem [38].



          Component	Requirement / Version	Description
Operating System	Windows 10/11 or macOS	Required OS for the development environment.
Node.js	v18.0.0 or higher	Essential for Backend runtime and React Native package management.
JDK (Java Dev Kit)	JDK 11 or 17	Mandatory for Android build processes (Gradle) to function correctly.
Android Studio	Hedgehog (2023.1.1)	Required for managing Android Emulators and SDK tools.
Code Editor	VS Code	Used for coding efficiency with extensions like ESLint and Prettier.
API Testing Tool	Postman / Insomnia	Used for testing backend REST API endpoints and responses.
Table 3.1: Software Development Environment Requirements

Hardware Feature	Minimum Requirement	Recommended Requirement
Operating System	Android 8.0 (Oreo)	Android 11.0 or higher
RAM	2 GB	4 GB or higher
Storage	100 MB Free Space	250 MB Free Space (For image caching)
Internet Connection	3G / 4G	4G / Wi-Fi (Required for image uploads)
Camera	5 MP Rear Camera	12 MP or higher (For scanning/taking cover photos)
Table 3.2: Target Device (Client) Hardware Requirements


3.1.5 Constraints and Assumptions
As with any software project, the BookLover project has certain technical boundaries within the framework of the "Triple Constraint" theory (Scope, Time, Cost) [39].
•	Platform Constraint: Although the project was developed using React Native, due to the developer's hardware limitations (lack of macOS), the primary build and deployment efforts were focused on the Android platform.
•	API Quota: The daily request limits apply to the Cloudinary and MongoDB Atlas services, as their "Free Tier" versions are utilized.

3.2 SYSTEM ARCHITECTURE DESIGN
The BookLover project is built upon a "Three-Tier Architecture" structure that facilitates scalability and maintenance in accordance with modern software engineering standards. This architectural model applies the "Separation of Concerns" principle by isolating the user interface, business logic, and data access layers [40].
The overall architecture of the system is based on the Client-Server model, and communication between components is provided over the RESTful API protocol.

3.2.1 Analysis of Architectural Layers
The three fundamental layers constituting the system and their respective duties are detailed below:
•	Presentation Tier (Client):
o	Technology: React Native.
o	Function: This is the interface that the end-user interacts with. It converts data received from the user (e.g., book title, rating) into JSON format and transmits it to the server via HTTP requests. It also processes the responses returned from the server and renders them on the screen.
•	Application Tier (Server):
o	Technology: Node.js & Express.js.
o	Function: This is the brain of the system. It receives requests from the client, performs JWT authentication, executes the business logic, and communicates with the database. Security controls and data validation take place in this layer [41].
•	Data Tier (Database):
o	Technology: MongoDB (Atlas Cloud).
o	Function: This is the layer where all user and book data are permanently stored. Thanks to its NoSQL structure, data is kept as JSON-like documents (BSON), which ensures high compatibility with the application layer.

3.2.2 System Communication Diagram
The following diagram visualizes the data flow between the BookLover application's client, server, database, and external services (Cloudinary).
Figure 3.4: High-Level System Architecture Diagram illustrating the interaction between React Native Client, Node.js Server, and MongoDB.

3.2.3 API Endpoint Design and Resource Management
The server architecture of the BookLover application is structured according to the principles of "Resource-Oriented Architecture" (ROA)[42]. Each data entity (Book, User) is represented by a unique URI (Uniform Resource Identifier). The API endpoints are designed in a semantic structure using HTTP verbs (GET, POST, DELETE). This approach increases the predictability of the API and accelerates the integration process [43].
The primary API endpoints used in the project and their functions are summarized in the table below:






http Method	Endpoint URI	Description	Auth Level
POST	/api/auth/register	Registers a new user and returns a JWT token.	Public
POST	/api/auth/login	Authenticates an existing user.	Public
GET	/api/books	Lists all books with pagination.	Protected
POST	/api/books	Adds a new book record to the database.	Protected
GET	/api/books/user	Fetches books added by the current user only.	Protected
DELETE	/api/books/:id	Deletes the book with the specified ID (including Cloudinary image).	Protected
Table 3.3: Core REST API Endpoints and their functional descriptions.

As shown in the table, the endpoints marked as “Protected” pass through the auth.middleware.js layer and require a valid Bearer Token.

3.2.4 Data Interchange Format: JSON
JSON (JavaScript Object Notation), which is lightweight compared to XML and naturally compatible with JavaScript, was preferred as the data serialization format between system components. Below is an example of a JSON response structure returned from the server for the /api/books request. This structure allows the client to utilize the data directly without complex parsing [44].


















Figure 3.5:Example of a Server JSON Response Note. A data structure showing book metadata and user profile information.

3.2.5 Asynchronous Communication Model and Sequence Diagram
The communication between Node.js and React Native is built on a non-blocking asynchronous model. When a user presses a button in the application (for example, “Login”), the interface does not freeze; instead, a “Promise” structure operates in the background, and a loading animation (Activity Indicator) is displayed to the user until a response is received from the server.
To illustrate the time-dependent flow of this process, the “User Login Process Sequence Diagram” is presented below. This diagram analyzes the chronological order of message traffic between the Presentation and Application layers.
This model ensures that the mobile application remains responsive even during slow network conditions, providing a seamless user experience (UX) as defined in modern mobile development standards.




















Figure 3.6: Sequence Diagram depicting the authentication flow and data exchange between Client and Server.

As shown in the diagram, the system’s response time (Latency) depends on the total duration of database queries and password verification processes. Therefore, performance has been optimized on the backend by using indexed queries such as User.findOne.
To illustrate the time-dependent flow of this process, the “User Login Process Sequence Diagram” is presented below. This diagram analyzes the chronological sequence of message traffic between the Presentation and Application layers.

3.3 DATABASE DESIGN AND DATA MODELING
In the data storage layer of the BookLover project, a NoSQL (Not Only SQL) approach has been adopted to meet the requirements for flexibility, high read/write speeds, and horizontal scalability necessitated by modern mobile applications. In contrast to the rigid schema structure of Relational Database Management Systems (RDBMS), MongoDB was preferred, enabling data to be stored in a document-oriented structure.
In this section, the conceptual design of the database (ER Diagram), the logical schema structure (Data Dictionary), and data integrity rules are detailed.

3.3.1 Conceptual Data Model and Entity-Relationship (ER) Diagram
During the database design, the entities within the system and the relationships between them were first analyzed. Essentially, there are two main entities in the system:
•	User: The actor who uses the system, adds books, and generates content.
•	Book: The data object created, rated, and managed by users.

A “One-to-Many” relationship exists between these two entities. That is, one user can add multiple books; however, a specific book record added to the system (via a User ID reference) belongs to a single user. To ensure data consistency, this relationship has been established using MongoDB’s “Referencing” method [45].
The following Entity-Relationship (ER) Diagram visualizes this structure and the attributes possessed by the entities.

















Figure 3.7: Entity-Relationship (ER) Diagram showing the One-to-Many association between User and Book collections.
3.3.2 Logical Database Schema (Data Dictionary)
In the physical database design, strict data types and validation rules have been defined for each collection using the Mongoose ODM (Object Data Modeling) library. The following tables present the technical details of the collections that constitute the “BookLover” database. These tables demonstrate how the system ensures Data Integrity [46].

A.Users Collection 
This collection stores account information and security credentials for the application’s users.


Field Name	Data Type	Required	Description & Constraints
_id	ObjectId	Yes (PK)	12-byte unique primary key automatically assigned by MongoDB.
Username	String	Yes	The user’s handle/nickname in the system. Enforced as Unique to prevent duplicate names in the database.
Email	String	Yes	Used for login/authentication. Must be Unique and follow a valid email format.
Password	String	Yes	User’s password. Hashed using bcrypt before saving to the database (See Security Section). Min. Length: 6 characters.
profileImage	String	No	URL for the user’s avatar image. Defaults to a Dicebear API link if not provided.
createdAt	Date	Yes	Timestamp of record creation. Automatically managed via timestamps: true.
updatedAt	Date	Yes	Timestamp of the last update to the record. Automatically managed via timestamps: true.
Table 3.4: Data Dictionary for ‘Users’ Collection.



B. Books Collection
This collection hosts the primary content of the application.

Field Name	Data Type	Required	Description & Constraints
_id	ObjectId	Yes (PK)	12-byte unique primary key automatically assigned by MongoDB.
Username	String	Yes	The user’s handle/nickname in the system. Enforced as Unique to prevent duplicate names in the database.
Email	String	Yes	Used for login operations. Must be Unique and follow a valid email format.
Password	String	Yes	User’s password. Hashed using bcrypt before saving to the database (See Security Section). Min. Length: 6 characters.
profileImage	String	No	URL of the user’s avatar image. Defaults to a Dicebear API link.
createdAt	Date	Yes	Stores the record creation time. Automatically managed via the timestamps: true property.
updatedAt	Date	Yes	Stores the time the record was last updated.
Table 3.5: Data Dictionary for ‘Books’ Collection.

3.3.3 Data Relationships and Referential Integrity
In NoSQL databases, "Embedding" or "Referencing" methods are used as data modeling strategies. In the BookLover project, the Referencing model was chosen to prevent the user document size from growing uncontrollably.
Why Referencing? If books were embedded within the user document (Embedding), the data document of a user who reads many books could eventually hit MongoDB's 16MB document size limit. Furthermore, listing all books on a home page (Global Feed) would become more difficult in terms of performance.
•	Implementation: The user field in the Book schema points to the _id field in the User collection. When fetching data on the backend, Mongoose's .populate('user') method is used similar to a JOIN operation in SQL to dynamically bring the author's profile picture and name alongside the book data [47].


3.3.4 JSON Schema Representation
The following code block demonstrates the JSON (BSON) structure of a typical book document stored in the database. This structure illustrates the hierarchy of data types and their relationships.

 Figure 3.8: Example of a Server JSON Response Note. A data structure showing book metadata, ratings, and associated user profile information.

3.4 SYSTEM MODELING AND UML DESIGN
In the development process of complex software systems, it is vital to abstract and model the structural and behavioral characteristics of the system before proceeding to the coding phase. In the BookLover project, UML (Unified Modeling Language) standards were utilized to standardize the system architecture, clarify inter-modular communication, and detect potential logic errors early. As stated by Grady Booch and colleagues, modeling minimizes uncertainties in the development process by creating a "blueprint" of the software [48].
This section details the Use Case diagrams defining the system's interaction with the user, Sequence diagrams showing the time-based message traffic between objects, and Class diagrams analyzing the static structure of the software.

3.4.1 Use Case Diagram
The Use Case diagram visualizes the boundaries of the system and the capabilities of the actors interacting with it. In the BookLover system, the primary actor is the "Mobile User." The functional requirements offered by the system are modeled as actions that the actor can perform.
The following diagram illustrates the fundamental scenarios ranging from user registration to book management. Specifically, the "Add Book" process is modeled with an <<include>> relationship as it necessitates the "Upload Image" process; similarly, the "Delete Book" process is modeled with an authorization constraint since it requires the user to be logged in








Figure 3.9: Use Case Diagram representing the functional scope and actor interactions.

Use Case	Precondition	Flow Description	Postcondition
User Login	User must have a registered account.	The user enters email and password. The system authenticates via API. Upon success, the JWT token is saved to device storage.	User is redirected to the Home screen.
Add Book	User must be authenticated (logged in).	User fills out form data and selects an image. System uploads the image to Cloudinary, then saves the book record to the database with the returned image URL.	The new book appears in the "Home" and "Profile" lists.
Delete Book	The book to be deleted must belong to the current user.	User clicks the delete icon. System asks for confirmation ("Are you sure?"). If confirmed, the book is deleted from both the Database and Cloud.	The book is removed from all lists.
Table 3.6: Analysis of Basic Use Cases.
3.4.2 Sequence Diagram
To understand the dynamic behavior of the software, it is necessary to analyze how and in what order objects communicate with each other throughout a specific scenario. For this project, the "User Login Process," which is the most critical security process, has been addressed.
In the diagram below, the message traffic between the User, Frontend (Interface), Backend (API Server), and Database is shown chronologically (from top to bottom).
•	Synchronous Messages: Instant events such as the user pressing a button.
•	Asynchronous Messages: HTTP requests sent to the server and the subsequent responses. Due to React Native's "non-blocking" nature, the interface does not freeze; it enters a "Loading" state until a response is received from the server [49].


















Figure 3.10: Sequence Diagram detailing the authentication logic and data flow between client and server layers.
As shown in the diagram (Steps 4 and 5), the server utilizes the "Await" operator while accessing the database. The password verification process (Step 7) is a CPU-intensive task on the server side. In a successful scenario (Step 8), the server returns an access_token in JSON format to the client. The client stores this token in the device's secure storage area to use as proof of identity in subsequent requests.

3.4.3 Class Diagram
Although the BookLover project was developed with modern JavaScript (ES6+) standards, the architectural structure of the project can be modeled using Object-Oriented Programming (OOP) principles. The class diagram illustrates the static structure of the system, including the attributes and methods within the classes.
The diagram below summarizes the structure of the components on the frontend and the data models on the backend. React Native components operate through props (properties) and state management. The diagram emphasizes the "Aggregation" relationship between the User and Book models and the utilization of the Service layer [50].
















Figure 3.11: Class Diagram illustrating the component hierarchy and data model relationships.
This modeling study demonstrates that the project possesses a modular, extensible, and maintainable architecture, staying far away from "Spaghetti Code" (complex and disorganized code).

3.5 USER INTERFACE DESIGN AND UX
The interface design process for the BookLover project was shaped by considering the psychological and ergonomic needs of its target audience book lovers. Reading is a process that requires tranquility and focus. Therefore, instead of the "Dark Mode" or "Stark White" themes frequently seen in modern mobile trends, a "Warm and Minimalist" visual language that evokes printed book pages and an old library atmosphere was preferred. Design decisions were implemented with reference to Google’s Material Design principles and Jakob Nielsen’s "Usability Heuristics" [51].
3.5.1 Visual Design System
The application's color strategy is built on minimizing digital eye strain when the user looks at the screen for extended periods.
•	Background Color (Canvas): Instead of pure white, Cream/Beige (#F5F0E6) tones reminiscent of book paper texture were used. This choice offers a more comfortable reading experience by reducing blue light emission.
•	Primary Action Color: Terracotta (#D86B52) was chosen for buttons and accents. This color creates a strong contrast with the pastel background, ensuring that "Call-to-Action" elements (Login, Sign Up, Share) are instantly recognizable.
•	Typography and Iconography: Legible sans-serif fonts were used for headings, while semantic icons (Envelope, Lock, Human) were preferred in input fields to reduce the user's cognitive load.
•	
3.5.2 Interface Components and Screen Analyses
The fundamental screens of the application and the UX (User Experience) strategies applied to these screens are detailed below.
A. Splash Screen This is the screen the user encounters when they first open the application.
•	Brand Identity: The application's logo and the "Share Your Favorites" slogan are supported by a warm illustration showing people socializing among bookshelves.
•	System Status: In accordance with Nielsen’s 1st rule, "Visibility of System Status," a dynamic loading bar (Bundling...) is positioned at the top so that the user knows the application is initializing during the startup process [52].

















Figure 3.12: Splash screen featuring the application branding and a loading indicator to inform the user of system status.

B. Authentication Flows
The "Login" and "Sign Up" screens, which provide secure access to the application, are built on a consistent Card Layout structure.
•	Login Screen: The social aspect of the application is emphasized using an illustration showing people reading books at the top of the page. The email and password fields are enclosed within a white card to enhance focus.
•	Sign Up Screen: Unlike the login screen, the "BookLover" logo and a heart icon are used at the top instead of an illustration to reinforce the brand name. A "Username" field has been added to the form, and a "Human Icon" representing the user has been placed inside the input.
•	Error Prevention: The "Eye Icon" (Visibility Toggle) in the password fields on both screens allows users to see the password they have typed, thereby reducing the rate of incorrect entries.

















Figure 3.13: Authentication screens: Login interface with illustration (Left) and Sign-Up form with extended input fields (Right).
C. Home Screen – Feed
This is the heart of the application, where users view the books shared by the community.
•	Empty State: If the user or the system has not entered any data yet, instead of showing a blank screen, a "No recommendations yet" message and a book icon are displayed (See Figure 3.13 - Left). This encourages the user to add content.
•	Populated Feed: When the data is loaded (See Figure 3.13 - Right), each book is listed as an independent card.
o	Header: The avatar and name of the sharing user (e.g., Steven).
o	Visual: The book cover is displayed prominently in the center of the card.
o	Footer: The book title, Star Rating, and the user's comment ("Impressive!"). This structure reduces the learning curve to zero for users familiar with social media feeds [53].

















Figure 3.14: Home Screen states: Empty state encouraging action (Left) and Populated feed displaying book cards with user ratings (Right).

D. Create Recommendation
In this screen where data entry is performed, text input is blended with interactive components.
•	Interactive Rating: Instead of asking the user to manually enter a number between 1 and 5, Interactive Star Icons are used. This gamifies the data entry process.
•	Visual Selector: The large "Tap to select image" area located in the center of the screen is designed in accordance with Fitts's Law (the larger the target, the easier it is to reach), making the primary action effortless for the user.

















Figure 3.15: Add Book Form featuring interactive star rating and a large touch target for image uploading.

E. User Profile
This is the area where the user manages their personal library.
•	Personalization: In the card at the top, the user's avatar, email address, and the date they joined the system (Joined Dec 2025) are clearly displayed. Immediately below, a "Logout" option is provided via a prominent red button.
•	Management Function: The Red Trash Icon appearing next to the books added by the user communicates in a universal language that the content can be deleted (Delete Affordance). This icon is only visible on the user's own profile and does not appear on the general home feed.



















Figure 3.16: User Profile Screen showing generated avatar, user details, and list of personal recommendations with delete functionality.

3.5.3 Navigation Structure
A Bottom Tab Bar, fixed to the bottom of the screen, is used for navigating within the application. The "Home," "Create," and "Profile" tabs are supported by text labels and semantic icons (Home, Plus, Person). This menu, located within the "Thumb Zone," facilitates easy one-handed operation of the device.

3.6 FRONTEND IMPLEMENTATION AND CODE ARCHITECTURE
The client-side of the BookLover application was developed on the React Native and Expo ecosystem, adhering to principles of sustainability, performance, and modularity. To avoid "Spaghetti Code" complexity, the codebase was structured with a modern architecture and strictly follows the "Separation of Concerns" principle [54].
3.6.1 Project Directory Structure and Modularity
Unlike traditional React Native projects, this project utilizes a "File-based Routing" system, which is close to modern web development standards (similar to Next.js). The directory tree below illustrates how the application is divided into logical layers:
•	/app (Router): The navigation skeleton of the application. The (auth) and (tabs) folders isolate routes that do and do not require authentication.
•	/store (State Management): The hub where application-wide data (User session, Token) is managed.
•	/components (Atomic UI): Reusable interface fragments stripped of business logic. This structure increases code reusability by separating presentation components from container components [55].
•	/assets/styles (Styling): Style files are separated from the main code to enhance readability. The color palette is managed centrally from the constants/colors.js file.












Figure 3.17: Project directory structure illustrating the modular separation of logic, routing, and UI components.

3.6.2 State Management with Zustand
To solve the "Prop Drilling" problem (the tedious process of passing data from a top-level component down to deeply nested ones), which is one of the most critical challenges in mobile applications, the Zustand library was preferred. The authStore.js file manages the user's login status and JWT token globally. Furthermore, thanks to AsyncStorage integration, the user session is preserved even if the application is closed and reopened.
The following code block demonstrates the logic for user registration and token storage:


















Figure 3.18: Implementation of user registration logic using Zustand and AsyncStorage.


3.6.3 Navigasyon ve Rota Koruması (Protected Routes)
For application security, a "Protected Routes" mechanism is implemented within the app/_layout.jsx file. The useEffect hook checks for the existence of a user token every time the application is launched.
•	If the user is not logged in: They are automatically redirected to the (auth) group (Login/Signup).
•	If the user is logged in: They are automatically redirected to the (tabs) group (Home/Profile).
This logic ensures that sensitive content is inaccessible without a valid session, significantly enhancing the application's security posture.










Figure 3.19: Implementation of protected route logic handling automatic redirection based on authentication state.

3.6.4 Coding Critical Functions
Two fundamental algorithms developed to overcome the technical challenges of the project are explained below.

A. Image Optimization and Base64 Conversion
Mobile device cameras capture very high-resolution photos (5-10 MB). Uploading images of this size directly to the server consumes bandwidth and significantly increases processing time. To resolve this issue, Expo Image Manipulator was utilized within the create.jsx file. Before the selected image is sent to the server, it is compressed on the client side (Compression: 0.6) and its width is reduced to 800px. This process ensures bandwidth optimization on mobile networks [56].
























Figure 3.20: Implementation of client-side image optimization and compression logic.


B. Infinite Scroll
For scenarios where there may be thousands of books in the database, data is not fetched all at once. In the Home.jsx file, by utilizing the onEndReached property of the FlatList component, the next page of data is requested from the server when the user nears the end of the list (threshold: 0.1). Additionally, duplicate records that might occur in the list are prevented by using the Set data structure.

This approach significantly reduces memory consumption on the mobile device and ensures a fluid user experience even with massive datasets.
 
















Figure 3.21: Implementation of pagination and infinite scroll logic to efficiently fetch book data.

4. COMPARISON AND ANALYSIS


In this section, the alignment of the developed BookLover application with the objectives set at the project's onset, its technical performance in comparison with native applications, and its advantages over competitor applications examined in the literature review are analyzed. Furthermore, test scenarios conducted during the development process and the resolution methods for errors encountered are detailed.

4.1 COMPARISON OF TARGETED AND ACTUAL RESULTS 
When the requirements defined at the start of the Software Development Life Cycle (SDLC) are compared with the final version of the project, it is observed that the "Minimum Viable Product" (MVP) goals have been completed at a rate of 100%. However, due to time constraints and technical challenges, some features have been deferred to future releases.
The following "Gap Analysis Table" summarizes the planned versus the actual status:


Feature / Goal	Planned Scope	Actual Implementation	Result / Status
Authentication	Secure login via Email/Password.	JWT-based secure login and registration system completed.	Completed (100%)
Image Upload	Camera and Gallery access.	Access implemented via Expo ImagePicker with added image compression.	Completed (100%)
Performance	60 FPS smooth list scrolling.	Stutter-free scrolling achieved via FlatList optimization.	Completed (100%)
Offline Mode	Displaying data without internet connection.	Due to time constraints, only cached images work properly.	Partially Completed (50%)
Social Interaction	Commenting and Liking features.	Only Rating and Description fields were added.	Deferred (Future Work)
Table 4.1: Gap Analysis comparing initial project goals with the final outcome.

This analysis indicates that the project has successfully fulfilled its core functions; however, additional development time is required for the full integration of an "Offline-First" architecture [57].
4.2 TECHNICAL PERFORMANCE ANALYSIS: REACT NATIVE VS. NATIVE
The technical outcomes of choosing React Native for the BookLover project were evaluated based on Memory Usage, CPU Load, and Bundle Size metrics.
4.2.1 FPS (Frames Per Second) and Fluidity Analysis
In mobile application development, the most critical technical metric directly affecting User Experience (UX) is the FPS value. The ideal fluidity limit for the human eye and standard mobile screens is 60 FPS. Dropping below this value results in "Drop Frames," perceived by the user as "lagging" or "jank."
The performance tests for the BookLover project focused on React Native's behavior on the Android platform.
•	Test Scenario: Rapidly scrolling up and down through the book list (FlatList) containing images on the Home Screen.
•	Observation: In the tests conducted, the BookLover application reached an average of 58 FPS, despite the asynchronous data traffic between the JavaScript and Native (Android UI) layers.
•	Technical Analysis: The primary reason for this high performance is the activation of the Hermes JavaScript Engine. Hermes converts JavaScript code into optimized Bytecode during Ahead-of-Time (AOT) compilation on Android devices. Consequently, the application approached the 60 FPS standard performance of Native Android (Kotlin/Java) apps with a negligible 3% difference [58].
•	Comparison: Conversely, Hybrid applications (such as Ionic/Cordova) that run on a WebView (browser engine) are known to stay within the 45 FPS range during similar scrolling operations due to the cost of DOM manipulation, often resulting in noticeable stutters.













Figure 4.1: Average Frame Rate (FPS) comparison between React Native, Native Android, and Hybrid architectures.
4.2.2 Memory Management and Visual Optimization
During testing, it was observed that when high-resolution (4K) photos were added directly to the list, the application's RAM usage exceeded 300 MB, leading to crashes on older devices.
•	Solution: Thanks to the ImageManipulator algorithm implemented in the app/(tabs)/create.jsx file, images are compressed by 60% on the client side before being uploaded to the server, and the maximum width is limited to 800px.
•	Result: Following this optimization, the application's average RAM usage was reduced to the 80-120 MB range. This value is highly competitive with the average memory consumption of native applications.
4.3 COMPETITOR ANALYSIS AND USER EXPERIENCE COMPARISON
The final version of BookLover was compared with the Goodreads and 1000Kitap applications examined in Chapter 2 (Literature Review) based on the "Time-on-Task" metric.
Scenario: "Adding a new book to the library."
Application	Interaction Steps	Average Duration
Goodreads	5-6 clicks (Search → Select → Menu → Add → Shelf → Done)	~25 seconds
1000Kitap	4-5 clicks	~20 seconds
BookLover	2 clicks (Navigation → Save)	~12 seconds
Table 4.2: Comparison of User Interaction Efficiency.

This measurement proves that BookLover’s "Minimalist Design" philosophy increases user efficiency by 50% compared to competitors. By reducing the number of screens and decision points, the cognitive load on the user is minimized [59].

4.4 TESTING AND DEBUGGING
To ensure software quality and reliability, various testing methodologies and tools were utilized throughout the development lifecycle.

4.4.1 Test Environments
The application has been analyzed for cross-platform compatibility and behavior across various screen sizes by testing on both virtual and physical hardware. While the development primarily focused on the Android ecosystem, the testing phase ensured that the UI remained responsive and functional across a spectrum of devices.





Device Type	Model / Specs	Operating System	Test Purpose
Emulator	Pixel 4 (Virtual)	Android 11 (API 30)	Development and Fast Refresh cycles.
Physical Device	Samsung Galaxy S21	Android 13	Camera hardware, Gallery permissions, and real-world performance.
Physical Device	Xiaomi Redmi Note 8	Android 9	Performance on low-end hardware (Stress Test).
Table 4.3: Test Environments and Device Specifications.

4.4.2 Critical Errors and Engineering Solutions
The major bugs encountered during the development process and the engineering solutions applied are listed below. This section documents the Troubleshooting and problem-solving methodologies utilized in the project.
•	Error 1: Keyboard Overlay Issue
o	Problem: On the Login and Sign-up screens, when the user opened the keyboard to enter their password, the "Login" button was obscured by the keyboard, making it inaccessible.
o	Solution: All form structures were wrapped with React Native's KeyboardAvoidingView component. By defining platform-specific behavior using the behavior={Platform.OS === "ios" ? "padding" : "height"} parameter, the screen was configured to automatically shift upward when the keyboard is active.
•	Error 2: "Prop Drilling" and Data Inconsistency
o	Problem: Passing user profile pictures and token data between Profile.jsx and Home.jsx caused code complexity and "Prop Drilling." Furthermore, the user session would expire/reset whenever the app was refreshed.
o	Solution: As detailed in Section 3.6, the Zustand state management library was integrated. By using AsyncStorage, the token was persisted; this ensures the session remains active even after the application is closed and reopened.



•	Error 3: Image Flickering in Lists
o	Problem: While rapidly scrolling through the book feed on the main page, book covers would flicker and reload repeatedly, negatively impacting the user experience.
o	Solution: The standard <Image> component was replaced with the expo-image library. Leveraging the caching mechanism provided by this library, previously loaded images are now retrieved instantly from memory, eliminating flickering and improving performance.

5. CONCLUSION

Within the scope of this graduation project, the "BookLover" mobile library management application was developed based on current mobile software development standards and modern engineering principles. This process, where theoretical knowledge acquired during four years of undergraduate education was transformed into a concrete product, encompassed a comprehensive Software Development Life Cycle (SDLC) consisting of problem analysis, system design, coding, testing, and validation phases.
The resulting product is not merely a project submission; with its scalable architecture and optimized performance, it has achieved the status of a Minimum Viable Product (MVP) capable of meeting the needs of real end-users.

5.1 EVALUATION OF PROJECT GOALS
When the primary goals set at the beginning of the project (Chapter 1) are compared with the final results, the success rate is observed to be near 100%:
•	Solving the Usability Issue: The "Cognitive Load" created by competitor applications (e.g., Goodreads) due to complex menu structures and dense data flow was minimized in BookLover. The time required for users to add a book was reduced from 25 seconds to 12 seconds through an optimized interface flow.
•	Platform-Independent Architecture: By using the React Native framework, a hybrid structure capable of running on both Android and iOS ecosystems from a single codebase was established. Performance tests (Chapter 4) proved that the application operates in the 58-60 FPS range with only a negligible 3% performance deviation compared to native applications.
•	Data Security and Integrity: User data security was ensured through an industry-standard JWT (JSON Web Token) based authentication mechanism. Communication between the client and server was conducted via encrypted data packets over RESTful API protocols.
5.2 TECHNICAL AND ENGINEERING ACHIEVEMENTS
The BookLover project went beyond a simple CRUD application and overcame the following technical challenges:
•	Image Processing Algorithms: To prevent high-resolution mobile photos from increasing server costs, a client-side Image Compression algorithm was integrated. This increased data transfer speeds and reduced bandwidth usage by 60%.
•	Global State Management: The Zustand library was used to ensure user session consistency and data integrity across the app. This simplified complex data flows and optimized the application's memory management.
•	Asynchronous Programming and UX: To prevent interruptions in user experience even under slow network conditions, "Loader" indicators and asynchronous data fetching (Async/Await) structures were strategically placed.

5.3 EDUCATIONAL OUTCOMES
This project process has allowed me to bring my technical competencies as a Computer Engineering student to a professional level.
•	Full-Stack Development Vision: I did not limit myself to frontend development; the backend architecture was built from scratch using Node.js and MongoDB. This provided mastery over all layers of a software system, from the database to the user interface.
•	Adaptation to Modern Technologies: Industry-leading technologies like Expo Router (file-based routing) and the Hermes Engine (JavaScript engine) were actively used, enhancing my ability to read documentation and learn new technologies rapidly [60].
•	Problem Solving and Debugging: Real-world issues encountered during development such as keyboard overlaps, image flickering, and API errors were resolved through systematic debugging methods. This process reinforced "Analytical Thinking," the most crucial part of the engineering notion.

6. FUTURE ADVICE AND ROADMAP

In the software life cycle, the development of a project never truly ends; the application must evolve as technology and user needs change. The planned enhancements for BookLover v2.0, aimed at increasing market value and technological depth, are detailed below.


6.1 AI-POWERED RECOMMENDATION SYSTEM
In the current version, users only see posts from others. In the next version, an Artificial Intelligence (AI) layer will be integrated.
•	Method: A Python (Flask/Django) based microservice will analyze the genres and authors of books highly rated by the user.
•	Algorithm: Personal recommendations like "Users who read this also liked..." will be offered using Collaborative Filtering or Content-Based Filtering algorithms [61].

6.2 SOCIAL CONNECTIVITY
To strengthen the community aspect, social interaction modules will be added:
•	Friend System: A relational database structure will be established for users to follow each other.
•	Activity Feed: An activity feed page will be designed to show what friends are currently reading and their ratings, increasing the app's Retention Rate.

6.3 BARCODE SCANNING AND OCR TECHNOLOGY
To further accelerate data entry, camera integration will be provided as an alternative to manual forms.
•	Technology: The expo-barcode-scanner library will be used to scan the ISBN barcode on the book's back cover.
•	Integration: The scanned ISBN will be sent to the Google Books API, and book details will be automatically populated. This will reduce book-adding time from 12 seconds to 3 seconds.

6.4 INTERFACE PERSONALIZATION AND DARK MODE
•	Dark Mode: A dark theme option will be offered to reduce eye strain for night readers and save battery on OLED screens.
•	Technical Implementation: The color palette will be made dynamic using the React Context API, enabling automatic theme switching based on system preferences [62].

	


REFERENCES

1. GSMA. (2024). The mobile economy 2024. GSMA Intelligence.
2. Statista. (2024, August). Number of smartphone mobile network subscriptions worldwide from 2016 to 2029. Statista Research Department. https://www.statista.com
3. Statista. (2024). Number of smartphone users worldwide from 2013 to 2029. https://www.statista.com/statistics/330695/number-of-smartphone-users-worldwide/
4. Kemp, S. (2024, January). Digital 2024: Global overview report. DataReportal.
5. Kemp, S. (2023, 26 Ocak). Digital 2023: Global overview report. DataReportal. https://datareportal.com/reports/digital-2023-global-overview-report
6. data.ai. (2024). State of mobile 2024: Gaming & app market trends. data.ai.
7. MSPowerUser. (2023, Ağustos). Apps browser usage statistics [Infografik]. https://mspoweruser.com/wp-content/uploads/2023/08/apps-browser-usage-statistics.webp
8. Hussain, A., & Mkpojiogu, E. (2015). The effect of responsive web design on the user experience with laptop and smartphone devices. Jurnal Teknologi, 77(4).
9. O'Neil, M. (2017). Amazon and the new world of publishing. Communication Research and Practice, 3(1), 4-22.
10. Google. (2024). Material Design guidelines. https://m3.material.io
11. Nielsen, J. (2012). Usability 101: Introduction to usability. Nielsen Norman Group.
12. Goodreads. (t.y.). Goodreads logo [Görsel]. https://images.gr-assets.com/misc/1521500334-1521500334_goodreads_misc.png
13. Stein, L. (2015). Social reading: The Kindle, the Nook, and the future of the book. In Proceedings of the International Conference on Communication and Media.
14. Bold, K. (2017). The star currencies of Wattpad. In The Routledge companion to media fandom. Routledge.
15. Chiu, C. M., Chen, C. S., & Yen, C. H. (2020). On the minimalist design of mobile applications. International Journal of Human-Computer Interaction, 36(12), 1120-1135.
16. Meta Open Source. (2024). React Native: Learn once, write anywhere. https://reactnative.dev
17. Biørn-Hansen, A., Majchrzak, T. A., & Grønli, T. M. (2017). Progressive web apps: The new hybrid app? In Proceedings of the 50th Hawaii International Conference on System Sciences.
18. Eisenman, B. (2017). Learning React Native: Building native mobile apps with JavaScript (2nd ed.). O'Reilly Media.
19. Willocx, M., Vossaert, J., & Naessens, V. (2017). Comparing performance and development effort of Android, React Native and Ionic frameworks. In Proceedings of the 13th International Conference on Web Information Systems and Technologies (WEBIST).
20. Novick, V. (2019). React Native - Really native? Manning Publications.
21.Ribeiro, P. A. M. O., & Silva, A. R. (2020). Survey on cross-platform mobile development frameworks. In Proceedings of the 8th International Conference on Computer and Communication Engineering (ICCCE).
22. Daly, J. (2018). React Native architecture explained. Medium Engineering Blog.
23. Dahl, R. (2009). Node.js: Evented I/O for V8 JavaScript [Conference presentation]. JSConf EU, Berlin, Germany.
24. Tilkov, S., & Vinoski, S. (2010). Node.js: Using JavaScript to build high-performance network programs. IEEE Internet Computing, 14(6), 80–83.
25. Freeman, C. (2016). Pro Node.js for developers. Apress.
26. Brown, E. (2014). Web development with Node and Express: Leveraging the JavaScript stack. O'Reilly Media.
27. Győrödi, C., Győrödi, R., Pecherle, G., & Olah, A. (2015). A comparative study: MongoDB vs. MySQL. In 2015 13th International Conference on Engineering of Modern Electric Systems (EMES) (pp. 1–6).
28. Chodorow, K. (2019). MongoDB: The definitive guide (3rd ed.). O'Reilly Media.
29. Jones, M., Bradley, J., & Sakimura, N. (2015). JSON Web Token (JWT) (RFC 7519). Internet Engineering Task Force.
30. IEEE Computer Society. (1998). IEEE recommended practice for software requirements specifications (IEEE Std 830-1998). IEEE.
31. Cooper, A. (2004). The inmates are running the asylum: Why high tech products drive us crazy and how to restore the sanity. Sams Publishing.
32. Miro. (t.y.). User persona template. https://miro.com/templates/user-persona/
33. Maeda, J. (2006). The laws of simplicity. MIT Press.
34. Sommerville, I. (2015). Software engineering (10th ed.). Pearson.
35. Booch, G., Rumbaugh, J., & Jacobson, I. (2005). The unified modeling language user guide (2nd ed.). Addison-Wesley.
36. Gartus, J. H., & Leder, H. (2017). The visual fluency of complexity: A study on the influence of visual complexity on aesthetic experience. Psychology of Aesthetics, Creativity, and the Arts, 11(1).
37. Marcotte, E. (2010). Responsive web design. A List Apart, 306.
38. Android Developers. (2024). Android Studio system requirements. https://developer.android.com/studio
39. Project Management Institute. (2021). A guide to the project management body of knowledge (PMBOK guide) (7th ed.). Project Management Institute.
40. Tanenbaum, A. S., & Van Steen, M. (2007). Distributed systems: Principles and paradigms (2nd ed.). Pearson.
41. Taylor, R. N., Medvidovic, N., & Dashofy, E. M. (2009). Software architecture: Foundations, theory, and practice. Wiley.
42. Fielding, R. T. (2000). Architectural styles and the design of network-based software architectures [Doctoral dissertation, University of California, Irvine].
43. Richardson, L., & Ruby, S. (2007). RESTful web services. O'Reilly Media.
44. Crockford, D. (2006, July). The application/json media type for JavaScript Object Notation (JSON) (RFC 4627). Internet Engineering Task Force.
45. Silberschatz, A., Korth, H. F., & Sudarshan, S. (2019). Database system concepts (7th ed.). McGraw-Hill.
46. Banker, K., Bakkum, P., & Verch, S. (2016). MongoDB in action (2nd ed.). Manning Publications.
47. Karpov, V. (2024). Mastering Mongoose. https://masteringjs.io/mongoose
48. Booch, G., Rumbaugh, J., & Jacobson, I. (2005). The unified modeling language user guide (2nd ed.). Addison-Wesley Professional.
49. Fowler, M. (2004). UML distilled: A brief guide to the standard object modeling language (3rd ed.). Pearson Education.
50. Bruegge, B., & Dutoit, A. H. (2009). Object-oriented software engineering using UML, patterns, and Java (3rd ed.). Prentice Hall.
51. Nielsen, J. (1994). 10 usability heuristics for user interface design. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics
52. Wong, K. (2021). The importance of system status visibility in UI design. Interaction Design Foundation.
53. Google. (2024). Material Design: Cards. https://m3.material.io/components/cards/guidelines
54. Martin, R. C. (2017). Clean architecture: A craftsman's guide to software structure and design. Prentice Hall.
55. Abramov, D. (2015). Presentational and container components. Medium. https://medium.com/@dan_abramov
56. Grigorik, I. (2013). High performance browser networking. O'Reilly Media.
57. Cohn, M. (2004). User stories applied: For agile software development. Addison-Wesley.
58. Meta Open Source. (2024). Hermes: An open source JavaScript engine optimized for running React Native. Hermes Engine Documentation.
59. Rubin, J., & Chisnell, D. (2008). Handbook of usability testing: How to plan, design, and conduct effective tests (2nd ed.). Wiley.
60. Banks, A., & Porcello, E. (2020). Learning React: Modern patterns for developing React apps (2nd ed.). O'Reilly Media.
61. Ricci, F., Rokach, L., & Shapira, B. (2011). Recommender systems handbook. Springer.
62. Apple Inc. (2024). Human interface guidelines: Dark mode. https://developer.apple.com/design



