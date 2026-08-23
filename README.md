# CS 255: Systems Analysis and Design Portfolio

**Scott Eremia-Roden**
Southern New Hampshire University
scott.eremia-roden@snhu.edu

## Contents

This repository contains two artifacts from the DriverPass project completed in CS 255.

- `Project One - Business Requirements Document.docx`: the business requirements document that captures the purpose, background, objectives, functional and nonfunctional requirements, user interface requirements, assumptions, limitations, and project schedule for the DriverPass system.
- `Project Two - System Design Document.docx`: the system design document that translates those requirements into a proposed architecture, supported by a use case diagram, two activity diagrams, a sequence diagram, and a class diagram.

Together, these documents cover the analysis and design phases of the systems development life cycle, from eliciting requirements with the client through producing a design that developers could implement.

## Reflection

### Project summary

DriverPass is a driver education startup founded by Liam, who identified that a large share of students fail their DMV driving test because existing training options do not adequately prepare them. He wanted a web-based system that would combine online DMV test preparation with scheduling for behind-the-wheel lessons. The client's core stakeholders were Liam as the owner, Ian as the IT officer, a secretary who manages reservations, and the drivers who deliver lessons. Students needed to register, purchase one of three training packages, take practice exams, and book lessons online, while staff needed to manage those reservations on the students' behalf, track driver and vehicle activity, and produce reports. The system also had to stay current with DMV rule changes, run in the cloud rather than on local hardware, and enforce role-based access so that each type of user could see only what their role required.

### What I did well

The part of this work I am most satisfied with is the traceability between the two documents. Every functional requirement in the BRD was written as a testable "the system shall" statement tied to a specific point in the client interview, and each of those statements maps to a use case, an activity, or a class in the design document. When I built the UML artifacts, I kept the actor names, use case names, and class names consistent across all five diagrams so that a reader could follow a single scenario, such as scheduling a driving lesson, from the use case diagram through the activity diagram, into the sequence diagram, and down to the classes involved. That consistency is something I insist on in my professional work, where a requirement that cannot be traced to a design element is usually a requirement that gets missed during testing, and it carried over naturally into these documents.

I was also deliberate about separating what the client asked for from what I inferred. Where the transcript was silent, for example on how DMV updates would actually reach the system or how payment data would be handled, I documented those as assumptions and limitations rather than folding them into the requirements as though the client had specified them.

### What I would revise

If I could revise one part of this work, I would strengthen the way I validated the requirements against all of the client's source material, not just the interview transcript. Liam provided a rough interface sketch alongside the interview, and my first pass at the registration requirements captured the fields he described verbally but missed several that appeared only in the sketch, including photographs for students and drivers, special-needs information, and a few contact fields. I caught and corrected this before submission, but it should not have required a second pass.

The improvement is procedural. In the future I would build an explicit checklist of every artifact the client supplies (transcripts, sketches, existing forms, sample reports) and cross-check each requirement against every item on that list before considering the requirements section complete. The interview is usually the richest source, but clients often communicate detailed expectations through the things they draw or hand over rather than the things they say.

### Interpreting user needs

I interpreted the DriverPass requirements by working from the stakeholder outward. For each person Liam described, I asked what that person needed to accomplish, what information they needed to see, and what they should be prevented from doing. That produced the six actors in the use case diagram and, from there, the role-based permission model that appears in both the nonfunctional requirements and the class design. The secretary's need to book lessons on behalf of students who call in, for instance, shaped the decision to give that role the same reservation capabilities as a student rather than a read-only view. Liam's stated concern about drivers modifying their own records led to the constraint that drivers can view their schedules but cannot edit reservations.

Considering user needs this carefully matters because a system that satisfies its technical specification but frustrates the people who use it will be worked around, and workarounds undermine the data integrity and accountability the client wanted in the first place. Valacich and George (2025) frame the analysis phase as the point where the cost of a misunderstanding is lowest; every requirement that is wrong at this stage becomes progressively more expensive to correct as it moves into design and implementation. I see this regularly in healthcare integration work, where a field that was misinterpreted during requirements gathering can take months to correct once it is embedded in interfaces and downstream reports.

### Approach to design

My approach to software design starts with understanding the workflows before committing to a structure. In this project that meant modeling the process view first, through the use case and activity diagrams, and only then deriving the object model. The class diagram was the last artifact I built, because by that point the behaviors each class needed to support were already clear from the sequence and activity diagrams. I find that designing the structure first tends to produce classes that reflect how the designer thinks rather than how the users work.

Going forward, the techniques I would carry into future analysis and design work are the ones that proved most useful here. Requirements traceability, where every design element can be tied back to a documented need, keeps scope honest and makes testing straightforward. Writing functional requirements in testable form from the beginning pays off later, particularly when development follows a behavior-driven approach in which those statements become the acceptance criteria that developers and testers share. Modeling the same scenario from multiple views (use case, activity, sequence, class) exposes inconsistencies that any single diagram would hide. Finally, I would continue to treat the client's non-verbal artifacts as first-class sources of requirements and to document assumptions explicitly wherever the client has not spoken, so that the gaps are visible and can be resolved with the client rather than filled silently by the designer.

## Reference

Valacich, J. S., & George, J. F. (2025). *Modern systems analysis and design* (10th ed.). Pearson.
