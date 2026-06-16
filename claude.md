## Claude commands
- **init**: it will create claude.md file
- **/frontend-design**:
- **skill**: A plain language file that teaches Claude exactly how to handle a task - your way, your standards, every time. It is writing the perfect onboarding doc for a brilliant new hire. you write it once.
    - step by step instructions
    - Your tone, voice, and style
    - Your quality criteria & format
    - Domain expertise & context
```
Give me a custom skill called scope a seizure in this project, what it should do is, 
whenever I say I wanted to add a seizure, the skill makes you ask me a good amount of sharp, 
clarifying questions about the seizure and the edge cases. Wait for my answer and restate the plan in one paragraph. 
Once I approve, then only it should build this. 
Overall, try to use the best practice possible and keep the skill as short as possible.
---
Call the scorpion's future skill I wanted to build an automatic job search which can search for jobs based on my profile and even ask some questions if needed, and tell and tell her the jobs I already have the open router key, so think of a model that can help me search for live jobs like the perplexity models.
```

## SKILL:
A skill is a markdown instruction file (SKILL.md), it is like standard operating procedure (SOP).
with out a skill, claude will guess and it will implement like what it thinks about.
A skill = a recipe file Claude reads before doing a complex task, so it follows environment-specific best practices rather than guessing. It's invisible to you as a user
It encodes:

 - Which libraries/tools to use
 - Environment-specific constraints
 - Step-by-step best practices
 - Common pitfalls to avoid
 - Output format expectations

### Claude Technical skills
 - Debugging Specific frameworks (React, Python, etc...)
 - Writing unit tests automatically
 - Code review and refactoring
 - API Integration helpers
 - Database query builders
 - Documentation generators
 - Security auditing code.
 - Migrating code from one technology to other technology
       - Structural changes
       - Behavioral
       - Review changes
### Chat Skills mostly are non-technical
 - Writing proposals, thumbnails, presentations
 - Analyzing sales data, pipelines
 - Content research and writing
 - Linkedin Posts, email campaigns
 - Basically anything business or content related

### How Skill Stay Lightweight yet powerfull (Progressive Disclosure)
 - Level1: Metdata (YAML Frontmatter)
    * Name
    * Description
    * When to use this skill
    * Minimal routing context
 - Level2: Core Instructions (Skill.md)
    * Step-by-step workflow
    * Best practices
    * Examples
    * Error Handling
 - Level 3: Supporting Resources
    + scripts/
    + references/
    + accessed only if requred

### Yaml FRONTMATTER ANATOMY    
<img width="737" height="495" alt="image" src="https://github.com/user-attachments/assets/78a15fe2-3db1-4a00-a9f6-b50c4507e707" />
<img width="787" height="497" alt="image" src="https://github.com/user-attachments/assets/699ea664-3c92-4f57-afc3-ccc42a80dfcf" />

### Ways of CREATE a CLAUDE SKILL
- SKILL CREATOR (GUI TOOL)
- MANUAL CREATION (MD + YAML files)
  * Write SKILL.md file
  * Edit SKILL.yaml for config
  * Customize behavior & Metadata
  * Handle Complex Skills
- CLAUDE CODE (REPO & MCP APP)
  * Create Skill folder
  * Version Control in repo
  * Develop modular skills
  * Integrate with MCP/cloud tools