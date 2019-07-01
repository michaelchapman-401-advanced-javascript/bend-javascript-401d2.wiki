# snapshot testing:

- A snapshot test renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. 
  * The test fails if the two snapshots do not match

- This is similar to testing React components. 
  * Instead of rendering the graphical UI, you can use a renderer to quickly generate serializable value for the react tree. 

- Snapshots are great tools for identifying unexpected interface changes. 

- You should treat snapshots as code
  * You should treat these as any other test or code block
  * Ensure they are readable by keeping them focused and short
  * The goal is to make snapshots easy to review in pull requests

- Tests should be deterministic
  * We are responsible for making sure the snapshots do not include platform specific data, the test should pass if the component has been left unchanged. 

- Use descriptive names
  * Just like with regular tests, you should use accurate naming conventions and descriptions in order for reviewers to understand what the snapshot is for.

- When a snapshot test runs, jest creates a snapshot file where it will compare the created reacted tree to. if they match the test will pass, else the test will fail. 
  * As a bonus, jest utilizes prettier in order to make the snapshots human-readable as well.

