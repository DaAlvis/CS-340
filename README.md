How do you write programs that are maintainable, readable, and adaptable?

Writing maintainable and adaptable programs means focusing on clear structure, modular design, and clean documentation. In this project, I used a separate CRUD Python module to handle all database interactions. That made the dashboard code cleaner, easier to read, and far simpler to update later. For example, if the database schema changes or we move to another data source, I’d only need to modify the CRUD module instead of rewriting the entire dashboard. This separation of concerns also improves debugging and collaboration. I could easily reuse or extend this CRUD module for other projects that use MongoDB or even adapt it to other NoSQL systems with minimal changes.

How do you approach a problem as a computer scientist?

When tackling the Grazioso Salvare project, I broke the work into small, testable parts: first connecting to the database, then confirming CRUD functionality, then layering in interactive Dash components one by one. I relied on incremental testing and version control to avoid large, hard-to-trace bugs. Compared to earlier courses, this project required more real-world problem-solving and integration across multiple technologies (Python, MongoDB, Dash). In the future, I’d apply this modular and iterative strategy to other client projects, always starting from data structure design and building upward to the interface layer.

What do computer scientists do, and why does it matter?

Computer scientists solve complex problems by designing systems that make information usable and actionable. In a project like this, the dashboard directly supports a company’s decision-making by transforming raw data into visual, interactive insights. For a company like Grazioso Salvare, this means they can identify animal rescue patterns, track operational metrics, and improve response strategies more effectively. That’s the impact of applied computer science of turning data into meaningful, real-world results.
