# CS-255 System Analysis and Design: DriverPass

**Chijioke Nwaogbe** · Southern New Hampshire University · Professor Christopher Eppenger

This repository is my CS-255 portfolio submission. It holds two documents for DriverPass, a fictional client:

| File | Project | What it shows |
|---|---|---|
| [Business_Requirements_Document.docx](./Business_Requirements_Document.docx) | Project One | Gathering the client's needs and turning them into functional and nonfunctional requirements |
| [DriverPass_System_Design_Document.docx](./DriverPass_System_Design_Document.docx) | Project Two | A system design built from those requirements, with UML diagrams and technical requirements |

## Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a new driver-training company owned by Liam. Ian is the company's IT officer. According to the client, more than 65% of students fail the DMV driving exam, often because they only memorize old tests, and DriverPass wanted to offer better preparation. They asked for a cloud-hosted web system that would let them:

- deliver online classes and practice tests
- let customers register, choose a training package, and book, change, or cancel two-hour driving lessons online or through the secretary
- assign each lesson to one of 10 drivers and cars without double booking
- stay current with DMV rule updates

Liam also wanted to see the data from any device, download reports, and know who created, changed, or canceled every reservation.

### What did you do particularly well?

I think I was best at turning the interview into specific, testable requirements. For example, I turned the client's scheduling concerns into rules like these:

- check that the driver, car, and customer are all free for the full two-hour lesson before confirming it
- track used hours so customers can't book more lessons than their package includes
- log every create, modify, and cancel action with the user and the time

I also kept Project One and Project Two connected. My use case, activity, sequence, and class diagrams all trace back to the requirements in the business requirements document. Examples:

- The `isActive` flag on `Package` exists so Liam can disable a package.
- The `ActivityLog` class answers his request to trace changes.
- The sequence diagram combines the final availability check and reservation save into a single database transaction to help prevent double booking.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise how the design handles training packages. Liam said he wanted to be able to customize packages in the future. My design only lets him disable a package and leaves adding or changing packages for a later release that needs a developer. To improve it, I would:

1. Add a package management page where the owner can create a package and edit its hours, sessions, price, and included features.
2. Expand the `Package` class to support those changes.
3. Add a "Manage Packages" use case to the diagrams.

That would meet a need the client actually stated instead of putting it off. I would also add simple wireframes for pages other than the student page, because Liam's sketch only covered that one page.

### How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I read the interview from each user's point of view: the customer, the secretary, the driver, the owner, and the IT admin. Then I listed what each of them needed to do. Those lists became the actors and use cases, and then the role-based access in the design. Some examples of how needs turned into design choices:

- Customers can call instead of booking online, so the secretary can register them and manage their lessons too.
- Drivers are on the road, so they record lesson notes from a phone or tablet.
- Ian didn't want to maintain servers, so the system is cloud-hosted.
- Sam warned about duplicate data, so records can only be changed online.

Considering the user's needs matters because a system can work perfectly from a technical point of view and still fail if people can't or won't use it. As a nurse, I have used electronic medical record systems at work, and I've seen how a poorly designed screen or workflow slows staff down and leads to workarounds and errors. Designing around the user's needs from the start costs less than fixing problems after release, and it's what makes people trust and adopt the system.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I start with the people and the problem before thinking about technology. I gather requirements through interviews and written notes, separate them into functional and nonfunctional requirements, and confirm the important ones with the client. I compared process modeling (data flow diagrams) with object modeling (UML), and I prefer the object model for systems like this one. It fits user roles and inheritance well, and it maps directly to object-oriented code and database tables. I still find a context diagram useful for explaining data flow to a non-technical client. I also believe that a simple and intuitive user interface plays an important role in the overall success of a system.

In future projects I would:

- use UML use case, activity, sequence, and class diagrams to move from requirements to design
- build low-fidelity wireframes early so users can react to the interface
- trace each requirement to a design element and a test
- plan the work with a Gantt chart or an Agile backlog
- review the design with the client often, so changes come up early when they are cheap

## AI Acknowledgment

I used generative AI to help with parts of the UML diagrams in Project Two and to help draft and organize this README reflection. I reviewed and edited all content so that it reflects my own work, experience, and understanding, and I take responsibility for everything submitted.

Anthropic. (2026). *Claude* (Opus 5.5) [Large language model]. https://claude.ai

