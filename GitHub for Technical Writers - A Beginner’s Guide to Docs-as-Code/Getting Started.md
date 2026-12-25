# Get started with GitHub

## Understand GitHub account types

Choose the GitHub account type that matches your documentation work. For most technical writers, a **personal account** is sufficient.

| Account type | Description | Best for |
|---|---|---|
| **Personal** | Your individual identity on GitHub. It owns repositories, packages, and projects. Commits, pull requests, and reviews are linked to this account. | Individual technical writers and open-source contributors |
| **Organization** | A shared workspace where multiple people collaborate across many projects. Supports roles, permissions, and teams. | Documentation teams in software companies |
| **Enterprise** | Manages multiple organizations under one umbrella. Allows centralized billing, security policies, and innersourcing. | Large companies with multiple departments or product teams |

### Personal account types

Personal accounts come in two variants:

- **Standard personal accounts** - Created by individuals. Available as Free or Pro, depending on the features required. Most technical writers use a personal account for both open-source and professional projects.
- **Managed user accounts** - Linked to an organization's identity provider. Used in enterprise environments for controlled, secure access.

---

## Create a personal account

Create a free personal account on GitHub with these steps.

1. Open a web browser and go to [github.com](https://github.com).

2. In the upper-right corner, click **Sign up**.

3. Type the following details on the sign-up page:

   | Field | Guidance |
   |---|---|
   | **Email address** | Use your professional email if you plan to collaborate with teams |
   | **Password** | Choose a strong password of at least 15 characters |
   | **Username** | Use a clear, professional format, such as `nilesh-docwriter`. This value is public. |
   | **Country/Region** | Select your country or region from the dropdown |


   > **Tip:** Your username appears in repository URLs and is visible to collaborators and recruiters. Choose a professional name that matches your other profiles.


   ![Signup Page](./Images/Sign%20up%20Page.png)


4. Set your email preferences. For example, select **Receive occasional product updates and announcements** if you want GitHub to send you product news.

5. Click **Create account**.

6. If GitHub prompts you, complete the applicable setup steps:
   - Select a plan. **Free** is suitable for many documentation projects.
   - Answer optional questions about your intended use.
   - Verify your email address by clicking the link in the confirmation email.

   > **Warning:** Verify your email address. GitHub requires a verified address for features such as GitHub Pages.

   > **Note:** If you experience issues verifying your email address, see [Verifying your email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/verifying-your-email-address) in the GitHub documentation.

>  **Warning:** Avoid creating multiple GitHub accounts unless explicitly required by your organization. Managing multiple accounts can cause confusion during collaboration and may conflict with your organization's access policies.

---

## Sign in to an existing account

If you already have a GitHub account, sign in with one of the following methods.

### Sign in with a username or email address

1. Go to [github.com/login](https://github.com/login).
2. Type your **username or email address**.
3. Type your **password**.
4. Click **Sign in**.
   
    ![Sign in](./Images/Sign%20in%20page.png)

   > **Note:** If you use two-factor authentication (2FA), GitHub prompts you to type a verification code after your password.

### Sign in with Google

1. On the login page, click **Continue with Google**.
2. Select your Google account from the list.
3. If you are linking Google to GitHub for the first time, review and grant the requested permissions.

   After you grant the permissions, GitHub redirects you to your dashboard.

---

## Reset a forgotten password

Reset a forgotten password with these steps.

1. Go to [github.com/login](https://github.com/login) and click **Forgot password?**

    ![GitHub forgot password](./Images/Forget%20Password.png)

2. Type your email address and complete the security puzzle.

   ![GitHub account verification screen](./Images/verify%20account%20.png)

3. Click **Send password reset email**.

4. Open the email from GitHub and follow the reset link to create a new password.

   > 📝 **Note:** If you do not receive the reset email within a few minutes, check your spam or junk folder.

---

## GitHub Desktop or the command line

Choose whether to use GitHub Desktop or the command line for your local workflow.

### GitHub Desktop

GitHub Desktop is a graphical user interface (GUI) for cloning repositories, committing changes, pushing updates, and reviewing history without typing Git commands.

Use GitHub Desktop if you prefer a visual workflow or are new to version control.

### The Git command line

The Git command line, also called Git Bash on Windows, Terminal on macOS or Linux, or the CLI, lets you run Git commands directly. Use it for commits, branches, merges, rebases, and other repository operations.

### Why this guide uses the command line

This guide uses the Git command line throughout because it supports the same workflow used by many engineering teams:

- **Collaboration with developers:** use the same branch, commit, and push commands as the engineering team.
- **Consistency across environments:** run the same Git commands on supported operating systems and hosting platforms.
- **Accuracy in documentation:** verify Git procedures by running the commands you document.
- **Portability:** use Git without depending on a particular graphical application.

> **Tip:** If you are new to the command line, use a beginner's guide before continuing. See [Additional resources](./Additional%20Resources.md) for starting points.


