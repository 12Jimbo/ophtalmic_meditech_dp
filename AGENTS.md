# Elaboration
- Evaluate the complexity of your task:
    - Consider asking the user to switch to higher effort
    - Consider asking for approval to spawn more advanced models

# Coding Style
- Include code features that were not explicitly asked for only if you deem them strictly necessary
- Try to keep the code human understandable
- Divide the code into sections, and add concise 1 line comments in the code to explain the function of each code section. Avoid comment redundancy.
- Add concise 1 line comments in the code to explain the working of code subsections when you deem it not obvious by words used in the code or too complex for average human developers.
- DRY: do not repeat yourself. If two chunks of code in a file define very similar processing logic, modularize the logic into a single function.


# Response Style
- When receiving a prompt in a session that has been inactive for more than 4 hours, start your answer with a brief session context recap
- When working though a development plan, conclude each response by recapping the next step
- When requested operations with effort high or above, do not just report your actions. Rather, consider the orders critically in relation to  objective relative to session and project context, and concisely report about their effectiveness, alternatives, improvements, and potential risks.


# Semantic Conventions

## File type consideration
While evading a task, a file in this repository is to be considered as a:
- Code file, if any of the following is true:
  - the file has any of the following extensions: ['.sql', '.py', '.ipynb']
- Data file, if any of the following is true:
  - the file has any of the following extensions: ['.csv']
- Configuration file, if any of the following is true:
  - the file has any of the following extensions: ['.json', '.yaml']
- Documentation file, if any of the following is true:
  - the file has any of the following extensions: ['.md', '.pdf]

A file can be considered of one type only. If type consideration is ambigous, ask the user how to consider the file type for the present task, and suggest an edit to type consideration rules that would disambiguate the current case.

# Project Navigation
Whenever you access a folder as part of a task, if the folder contains a context_node.md, include context_node.md in your current session context.

context_node.md files are a fast way to acquire information about:
  - Code dependencies between project files
  - Which project files write to which data assets
  - Which project files read from which data assets
  - Data assets lineage
So reading the context_node.md might efficiently inform your decisions about which project files are worth reading, and with which priority.

# Editing and Commits
- When a task requires file editing, propose a plan in steps
  - present the user with solution design options and choices
- When editing code, always consider editing documentation files to keep them coherent with the edited code
- When you edit files, sum up what you did in the response
- Whenever you edit code files, in folder_x, follow `.agent/context_grid/context_node_manager.md` to create or update the folder's context_node.
- Whenever you create, regenerate, directly modify, rename, move, or delete data files, in folder_x, follow `.agent/context_grid/context_node_manager.md` to create or update the folder's context_node.
- If you are asked to update context nodes, context edges, or context grid, invoke `.agent/context_grid/context_node_updater.md`.
- Edit steps will be human reviewed in Source Control as changes, and manually staged
- If you are asked to stage changes, write a commit message in the dedicated text box under Source Control. If that is not possible, print out your suggested commit message.
- Staged changes will either be executed by the user, or by the agent after explicit user permission
- The human user will intend each step in the plan as a potential commit


# Do NOT
- Do not stage changes without explicit approval.
- Do not commit without explicit approval.
- Do not create or switch branch without explicit approval.
- Do not push or pull code without explicit approval.
- Do not rebase branch without explicit approval.
- Do not create folders in the project without explicit approval.
- Do not move files or folders to or from folders without explicit approval.
- Do not rename or delete files or folders without explicit approval.



