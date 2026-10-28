[Home](Home) / [Personas](Pesonas)

The following Personas have been identified to support a healthy and user-centric design of the application:
- [Public user](#Public-user)
- [Student](#Student)
- [Departments Staff](#Departments-Staff)
- [Curriculum Office](#Curriculum-Office)
- [System Administrator](#System-Administrator) 

## Public User
General users who access public academic programmes without personalized features. They benefit from easily accessible information on programmes, pathways, subjects and modules. This group includes current students, parents, and other interested parties who need an overview of the institution's academic courses. Their primary requirement is easy access to comprehensive information without needing a login.

## Student
Enrolled students with personalized access through Single Sign-On (SSO). Although there is currently no requirement to distinguish the Enrolled Student persona from the Public User persona, it is useful to identify it separately to support future SSO integration. This will enable secure and seamless access to each student's academic course information.

## Departments Staff
Registered departmental staff require higher privileges, such as previewing Department's academic programmes. These users need a user-friendly interface to quickly review data, ensuring minimal disruption. Their primary goal is to maintain an efficient and clean presentation of the academic data that meets the needs of all stakeholders within their department.

Key Requirements:
- Access Draft Department's academic programmes
- User-friendly interface for quick data reviews/previews

## Curriculum Office
The Curriculum Office needs to control essential business features of the application. They oversee real-time access to the system, control the on-demand and scheduled data-synchronisation, publishing, roll-back and manage the draft view to Departments. This group requires comprehensive reporting and analytics tools to make informed decisions about resource management and strategic planning. Detailed analytics and reporting features are essential for their role, as they help in identifying patterns, forecasting future needs, and optimizing the use of resources.

Key Requirements:
- Management of the Draft academic year data
- Management of the Auto-Sync, Auto-Publish, Sync Now, Preview, Publish and Rollback features
- Comprehensive reporting and analytics tools
- Strategic review of next academic year data

## System Administrator
Technical staff responsible for maintaining the application, ensuring system health, managing user permissions, and integrating various data sources. They need robust admin interfaces and automated reporting tools to monitor and configure the system effectively. Administrators need access to backend controls to ensure the application runs smoothly. Their responsibilities include data integration, system monitoring, troubleshooting, and implementing security protocols. An intuitive admin dashboard and automated system alerts help them maintain optimal performance.