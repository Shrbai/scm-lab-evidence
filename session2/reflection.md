\# Session 2 Reflection



\## Q1. How do Issues and pull requests together support change control?



Issues help developers record the reason for a change and its acceptance criteria. Pull requests allow developers to propose, discuss and review changes before merging them into the main branch. In this practical activity, I linked Pull Request #2 to Issue #1 using the closing keyword "Closes #1". This helps ensure that changes are properly controlled, documented and traceable.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict occurred because branch-a and branch-b modified the same line in the conflict-demo.md file with different deployment targets. Branch A used staging, while Branch B used production. I resolved the conflict by selecting staging first and production after approval. A team can reduce merge conflicts by communicating clearly, regularly pulling the latest changes and coordinating work on the same files.



\## Q3. What would be lost if people merged straight into main without a pull request?



Without a pull request, developers would lose the opportunity to review and discuss proposed changes before merging. This could increase the risk of introducing errors or unwanted changes into the main branch. It would also reduce traceability because there would be less evidence of why changes were made and reviewed. Pull requests help maintain software quality and support controlled collaboration.



