# Yet Another Discord Remote Management Software (YADRMS)

## Overview

YADRMS is a work-in-progress project aimed at creating a custom remote desktop application infrastructure. It automates tasks for multiple clients through a single Discord server. The project uses **Python** for the backend and **Next.js** for the frontend.

## Repository Features

- **Automated Dependency Management:**  
  Uses Renovate to automatically scan for and update dependencies.
- **CI/CD Pipelines:**  
  Utilizes GitHub Actions for continuous integration and deployment.

## Application Features

- **Channel Management:**  
  Automatically creates and manages text channels based on unique client MAC addresses.
- **Discord Bot Integration:**  
  Integrates with Discord to manage clients and handle messages using the Discord API.
- **Dynamic Client Script Generation:**  
  Generates and manages the client `main.py` script dynamically based on settings and modules.

## Maintenance

Maintaining YADRMS is streamlined with built-in automation:

1. **Review Renovate PRs:**  
   Regularly inspect the pull requests created by Renovate.
2. **Monitor CI/CD Pipelines:**  
   Ensure that all continuous integration and deployment workflows run successfully before merging.
3. **Merge PRs:**  
   Once tests pass and reviews are complete, merge the pull requests to keep dependencies and features up-to-date.

## Pipelines & Workflows

YADRMS uses GitHub Actions to automate key processes:

- **Issue Creation from Code Annotations:**  
  - **Workflow:** `code-to-issue-and-branch.yml`  
  - **Trigger:** Push events  
  - **Steps:**  
    - Checkout repository  
    - Extract code annotations  
    - Create GitHub issues based on annotations

- **Changelog Updates:**  
  - **Workflow:** `update-changelog.yaml`  
  - **Trigger:** Push to code branches  
  - **Steps:**  
    - Checkout repository  
    - Extract the latest commit messages  
    - Update the changelog  
    - Commit and push the changes  
    - Trigger the pages workflow

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for further details.

## Additional Resources

- [How-To-Code Guidelines](How-To-Code.md)
- [EULA](EULA.md)
- [[Project Website](https://isaaclins.com/YADRMS/)](https://isaaclins.com/YADRMS/)

## Contributors

The repository currently lists **3 contributors** who have helped shape the project.

## Languages & Statistics

- **TypeScript:** 66.8%
- **Python:** 24.0%
- **JavaScript:** 7.1%
- **CSS:** 2.1%

---

*This page serves as an overview of the YADRMS project. For more detailed information, please refer to the README or the corresponding documentation files in the repository.*

---