# Jupyter Notebook in Docker

## Project Overview
This project provides a lightweight and reproducible environment to run Jupyter Notebook inside a Docker container. By using Ubuntu as the base image and installing only essential packages, the setup ensures simplicity, efficiency, and portability. The container exposes Jupyter Notebook on port 8888 and is configured to run without authentication tokens or passwords, making it easier to use in controlled environments.

## Why I Did This Project
The purpose of this project is to create a clean and isolated environment for running Jupyter Notebook without relying on local installations. It allows for consistent development across different systems and eliminates dependency conflicts. This project also demonstrates how to build a minimal Docker image that supports Python and Jupyter Notebook, which is useful for data science, machine learning, and educational purposes.

## Challenges Faced
- Ensuring the Docker image remained lightweight while still functional
- Avoiding unnecessary packages and dependencies that could increase image size
- Configuring Jupyter Notebook to run smoothly inside a container without interactive prompts
- Managing environment variables to prevent issues during installation
- Handling security considerations while disabling token and password authentication for ease of use

## Problems Solved
- Created a reproducible environment that works across different operating systems
- Simplified the installation process by automating dependency setup within the Dockerfile
- Reduced image size by using `--no-install-recommends` and cleaning up package lists
- Enabled seamless execution of Jupyter Notebook without requiring manual configuration
- Provided a ready-to-use environment for developers, data scientists, and learners to focus on their work instead of setup issues

## How to Use
1. Build the Docker image:
   ```
   docker build -t jupyter-docker .
   ```
2. Run the container:
   ```
   docker run -p 8888:8888 jupyter-docker
   ```
3. Access Jupyter Notebook in your browser at:
   ```
   http://localhost:8888
   ```

---

Would you like me to also add a **section on best practices and security considerations** for running Jupyter in Docker, since you disabled token and password authentication? That could make the README more complete and professional.
