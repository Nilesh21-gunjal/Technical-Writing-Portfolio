# Create and manage repositories
## What is a repository?
A repository stores a project's documentation, configuration files, and assets with the complete history of every change. Contributors can use that history to review modifications, restore an earlier version, and trace how the content changed.
Repositories can have one or more collaborators and support two visibility settings:
- **Public:** visible to anyone on the internet; suitable for open-source documentation projects.
- **Private:** accessible only to the repository owner and explicitly added collaborators; suitable for internal or proprietary documentation.
For a documentation team, the repository is the shared source for the project files and their review history.

## Create and clone a repository from GitHub
### Create an empty repository on GitHub
1. Go to [github.com](https://github.com) and sign in to your account.
 
**Note:** If you do not have a GitHub account, see [Getting Started with GitHub](./Getting%20Started.md) for setup instructions.

2. In the upper-right corner, click **+**, then click **New repository**.
    
  ![New Repo](./Images/new%20repo.png)
    
3. Under **Owner**, select the account or organization that will own the repository.
    
  ![Choose owner](./Images/Choose%20an%20owner.png)
    
4. In the **Repository name** field, type a concise, descriptive name. To add context, type a short description in the **Description** field.
  
  **Tip**: Use lowercase letters and hyphens for repository names (for example, *product-docs* or *api-reference*). This keeps names consistent across operating systems and avoids URL encoding issues.

![Repo name and description](./Images/Repo%20Name.png)

5. Select a visibility setting:
   - Select **Public** for documentation that anyone can access.
   - Select **Private** for internal or restricted documentation.

**Note:** For more information, see [About repository visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility) in the GitHub documentation.
   
6. Under **Initialize this repository with**, configure the options in the table:

   | Option | Recommended Action | Reason |
   |---|---|---|
   | Add a README file | ✅ Select | Creates a default landing page for the repository |
   | Add .gitignore | ⬜ Leave unselected | Not required for documentation-only repositories |
| Add a license | ⬜ Leave unselected | Add a license later if your organization requires one |

   > **Note:** The optional **template** and **GitHub Marketplace apps** settings are not required for a standard documentation repository. You can configure these later if needed.

7. Click **Create repository**.
    ![Configuration](./Images/Repo%20creation.png)
    
 GitHub creates the repository and displays the repository home page.
 
   ![Output page](./Images/Output%20after%20repo%20creation.png)

### Clone the repository to your computer
Clone the repository to create a local copy that you can edit with your preferred text editor.

1. On the repository home page, click **Code**.

2. In the dropdown, select a clone method, then copy the URL:

   | Method | When to Use |
   |---|---|
   | **HTTPS** | Recommended for beginners. Works on all networks without additional configuration. |
   | **SSH** | Recommended for regular contributors. Requires SSH key setup but avoids repeated password prompts. |

   >  **Tip:** If you are new to GitHub, use HTTPS. You can switch to SSH later once you are comfortable with the workflow. See [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) for setup instructions.

3. Open a terminal (macOS or Linux) or Git Bash (Windows).

4. Navigate to the directory where you want to store the repository:
   
   ```bash
      cd path/to/your/folder
   ```

5. Run the clone command with the URL you copied:

   ```bash
   git clone <repository-url>
   ```

   **Example:**

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

6. After Git clones the repository, navigate to its folder:

   ```bash
   cd your-repo-name
   ```

After cloning, the local copy points to the GitHub repository. You can commit local changes and push them to that remote repository.



   

