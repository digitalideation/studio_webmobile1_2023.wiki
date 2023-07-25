# Requirements engineering
Requirements engineering for a software project *"involves finding out what people want from a computer system, and understanding what their needs mean in terms of design"* (source: [Interaction Design Foundation](https://www.interaction-design.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/requirements-engineering)). The process of requirements engineering includes setting the scope of the project based on research and communication with stakeholders. Many of the typical requirments engingeering techniques are covered in our UX classes, in this class we will keep this phase shorter since we focus on the implementation of the project.


## User stories
*"A user story is an informal, general explanation of a software feature written from the perspective of the end user. Its purpose is to articulate how a software feature will provide value to the customer."* (source: [Atlassian](https://www.atlassian.com/agile/project-management/user-stories)).

User stories can be expressed in the following form:

*"As a [persona], I want to [functionality], so that [benefit]."*

Here are some example user stories for Ilias:
- As a lecturer, I want to create a project assignment for my class, so that my students are informed.
- As a student, I want to see when the deadline is for my project delivery, so that I can plan my work.
- As a student, I want to receive an email 1 day before the deadline, so I don't miss any assignments.
- As a lecturer, I want to download all handed-in projects in one go, so that I can review them efficiently.

## Functional requirements
While the user story is written from the perspective of user, functional requirements are formulated from the perspective of what a system must be able to do. A user story is typically broken down into multiple functional requirements. The functional requirements should be very granular and as detailed as possible. In a larger team, it is possible that you, as a developer, receive user stories from the UX team or product manager and it is your role to break them into functional requirements.

From the above user stories we can derive the following functional requirements for Ilias (and more)
- Users can log in to the systems.
- Users can have a lecturer or a student role for each class.
- Students and lecturer are assigned to classes based on MyCampus
- Lecturer can create assignments for their classes and set a deadline
- Students can access information about assignments of the classes they are enrolled in
- The system sends a reminder email 24 hours before a deadline to all students enrolled in the class
- Students can upload files to assignments to hand in their work
- Multiple submissions can be downloaded in bulk (zip file) by a lecturer
- ...


## Non-functional requirements
A non-functional requirement specifies how a system should do something.

Some examples 
- Multi-language support (German, English)
- Scalability (10'000 concurrent users)
- Performance (time to interaction < 1s)
- Supported browsers (Chrome version xy, Firefox, ...)
- Responsiveness (works on mobile, desktop etc.)
- Security
- Accessibility (e.g. usable with a screen-reader)
- ...

# Architecture

## Database or content management system (CMS)? 
In this project, you can choose to work with a content management system (CMS) or a database. 
Compared to a database (relational or NoSQL), a CMS already does a lot of work for us. It makes it easier to define our content (by providing a UI) and to add content without needing a lot of technical skills. It also provides help to manage media content such as images, which databases typically don't offer. CMS typically also offer functionality such as scheduling when content should be published, multi-language support or the option to save draft. A CMS helps us decouple content (texts, images, etc.) from code. Designers and developers can work independently and still work together. For more complex applications, it can make sense to use a database instead of or alongside a CMS. 

We recommend the [Contentful CMS](https://www.contentful.com/) in this class. Contentful is a headless CMS, which means that it only stores the content, but not the presentation. In a traditional CMSs like Wordpress we would also store presentation (templates) in the CMS. We don't do that in a headless CMS. Instead, the content is accessed over an API and we can choose our own technology to display it. In our case, we will use Vue.js for that.


Choose a CMS if
- your end-users consume content, but don't create content
- you create your content manually
- you don't want to write backend code
- you want to keep the complexity of your project low  and/or you are a small team
- your content fits well into the CMS model (text, images, articles, ...)

Choose a database if 
- your end-users or business logic create data
- you want to bulk import lots of data
- you are up for a technical challenge and want to write backend code


## Reference architectures
Below you can find some reference architectures for your project. Depending on your data source, you may also have that as component in you architecture, for example if you access an additional REST API from the server or the client.


## CMS + frontend
![Architecture variant 1](resources/arch1.png)


## Relational database + backend + frontend
![Architecture variant 21](resources/arch2.png)


## NoSQL database + backend + frontend
![Architecture variant 1](resources/arch3.png)



You can get free credit for some services (Heroku, MongoDB Atlas) through the [Github student developer pack](https://education.github.com/pack). Or you can use the HSLU cloud managed by [Enterprise Lab](https://resource-form.enterpriselab.ch/).

# Your tasks
- Create a requirement analysis for your project: Write a small set of user stories. Derive functional requirements from them and define non-functional requirements. Document your user stories, the functional and non-functional requirements.
- Create a project architecture and document it with a diagram.

# Sources / reading material
1. [User stories](https://www.atlassian.com/agile/project-management/user-stories)
2. [Requirement engineering](https://www.interaction-design.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/requirements-engineering)
3. [Non-functional requirements overview](https://www.linkedin.com/pulse/non-functional-requirements-overview-bill-phillips)
4. [Writing non-functional requirements](https://www.linkedin.com/pulse/writing-non-functional-requirements-bill-phillips)
5. [Non-functional requirements](https://en.wikipedia.org/wiki/Non-functional_requirement)
6. [Contentful CMS](https://www.contentful.com/)
7. [Github student developer pack](https://education.github.com/pack)
8. [Requirements analysis](https://en.wikipedia.org/wiki/Requirements_analysis)
9. [HSLU Enterprise Lab resource request form](https://resource-form.enterpriselab.ch/)