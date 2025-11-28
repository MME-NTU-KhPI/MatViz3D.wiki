This guide covers the general workflow for the MatViz3D project.

## Repository & Git Flow

### Cloning the Repository
To get the code, open your terminal and run:

```bash
git clone [https://github.com/MME-NTU-KhPI/MatViz3D.git](https://github.com/MME-NTU-KhPI/MatViz3D.git)
cd MatViz3D
```
### Branches

We follow a strict branching strategy. Please adhere to these rules:

| Branch | Description | Access |
| :--- | :--- | :--- |
| **main** | Stores **README files** and the **latest release**. Stable version. | Read-only for most. No direct pushes. |
| **development** | Contains the **latest working changes** (variables). Integration branch. | Changes only via **Pull Requests (PR)**. |
| **feature/**\* | Feature branches (e.g., `feature/add-camera`). | Created from `development`. |
| **hotfix/**\* | Critical bug fixes. | Created from `development`. |

### Contribution Process

1.  **Update** your local repo:
    ```bash
    git checkout develop
    git pull origin develop
    ```

2.  **Create** a new branch:
    ```bash
    git checkout -b feature/your-feature-name
    ```

3.  **Make changes & Commit**:
    * Write **clear** commit messages in **English**.

4.  **Push** to GitHub:
    ```bash
    git push origin feature/your-feature-name
    ```

5.  **Open a Pull Request (PR)**:
    * Go to GitHub.
    * Create a PR targeting the **`development`** branch.
    * Request a **code review**.