> **Note**: This step assumes you have completed **Step 1 – [Google Cloud & Firebase Setup](https://github.com/lasswellt/playbook-library/wiki/Google-Cloud-&-Firebase-Setup)**. We will dive deeper into Quasar setup, router/Pinia configuration, and other advanced topics in **Step 3**.

---

## 2.1. **High-Level Architecture**

You’ll maintain one **host** repository and multiple **sub-project** repositories. For example:

1. **[example-host](https://github.com/lasswellt/pb-example-host)**
2. **[example-knowledge](https://github.com/lasswellt/pb-example-knowledge)**
3. **[example-administration](https://github.com/lasswellt/pb-example-administration)**

Each sub-project is a **Quasar** application that exposes part of your system via **Module Federation**. The **host app** is responsible for:

- **Global Routing** (directing users to the sub-projects)  
- **Global CSS & Theming** (common styles)  
- **Global Store** (Pinia)  
- **Shared Layouts** (header, sidebar, etc., if needed)

**Why Module Federation?**  
Module Federation (built into **Webpack**) allows you to load and integrate separate, independently built “microfrontends” (sub-projects) into a single host application. This approach is ideal for large-scale apps or multi-tenancy solutions where different teams maintain distinct parts of the system.

---

## 2.2. **Create Repositories on GitHub**

1. **Navigate** to your GitHub organization or personal account.
2. **Click on “[New Repository](https://github.com/new)”** and create each repo using the following settings:
   - **Owner**: e.g., `YOUR_ORG` or your username  
   - **Repository Name**: e.g., `example-host`, `example-knowledge`, etc.  
   - **Description**: *(Optional)* Provide a brief summary.  
   - **Visibility**: Choose either public or private.  
   - **Initialize** with a README if desired.  
   - **Add .gitignore**: Select the **Node** template.  
   - **Choose a license**: Select **MIT License**, or another license required by your organization.

3. **Create a Parent Folder Locally** for all your repositories:
    ```bash
    mkdir example-project
    cd example-project
    ```

4. **Clone Each Repository Locally**:
    ```bash
    # Clone the host repository
    git clone https://github.com/YOUR_ORG/example-host.git

    # Clone the knowledge sub-project
    git clone https://github.com/YOUR_ORG/example-knowledge.git

    # Clone the administration sub-project
    git clone https://github.com/YOUR_ORG/example-administration.git
    ```

5. **Set Up the Local Environment** so that your directory looks like this:
    ```
    example-project/
    ├─ example-host/
    ├─ example-knowledge/
    └─ example-administration/
    ```

---

## 2.3. **Folder Structure in Each Repository**

Inside **each** repository, create the following folders:

```
example-host/
|─ src/
├─ docs/
│  └─ README.md
├─ tests/
├─ config/
├─ build/
```

> **Commands to Create Folders:**
```bash
mkdir src
mkdir docs
mkdir tests
mkdir config
mkdir build
mv README.md docs/README.md
```

Repeat this structure for each **sub-project** repository (`example-knowledge`, `example-administration`, etc.). You may refine the file and folder arrangement based on your team’s preferences or existing best practices.

---

## 2.4. **Initialize Quasar in Each Repository**

### 2.4.1. **Install Quasar CLI Globally (If Needed)**
If you haven’t already installed the Quasar CLI in **Step 1**, do it now:
```bash
pnpm add -g @quasar/cli
```
> If you prefer not to install Quasar CLI globally, you can run commands locally (e.g., `pnpm quasar dev` or `pnpm quasar build`).

### 2.4.2. **Initialize Quasar in Each Repository**
From your **parent** directory (`example-project`), initialize Quasar in each repository:

```bash
# Initialize Quasar in the host repository
cd example-host
pnpm create quasar@latest

# Then in the knowledge sub-project
cd ../example-knowledge
pnpm create quasar@latest

# Then in the administration sub-project
cd ../example-administration
pnpm create quasar@latest
```

#### During the Quasar setup, follow these steps:
1. **Pick the App with Quasar CLI** option.  
2. **Select Quasar v2** (Vue 3 + `<script setup>`).  
3. **Choose the Quasar App CLI variant** → Webpack:  
   - **Native support for Module Federation**  
   - **Robust ecosystem**  
   - **Code-splitting and shared dependency management**  
4. **Answer the remaining prompts**:
    ```text
    ? What would you like to build? » App with Quasar CLI, let's go!
    ? Project folder: ...
    >   src
    ? Pick Quasar version: » Quasar v2 (Vue 3 | latest and greatest)
    ? Pick script type:
    >   Typescript
    ? Pick Quasar App CLI variant:
    >   Quasar App CLI with Webpack (v4)
    ? Package name: » host (or sub-project name)
    ? Project product name: ...
    ? Project description: ...
    ? Pick a Vue component style:
    >   Composition API with <script setup>
    ? Pick your CSS preprocessor:
    >   Sass with SCSS syntax
    ? Check the features needed for your project:
    (*)   Linting (ESLint)
    (*)   State Management (Pinia)
    (*)   axios
    ? Add Prettier for code formatting? ... yes
    ? Install project dependencies? (recommended) »
    >   Yes, use pnpm
    ```

> **Why Choose Webpack?**  
> We’re using **Webpack** because it provides **Module Federation** out of the box, allowing dynamic loading and integration of sub-projects (e.g., Knowledge, Administration) into the host application. Its advanced build capabilities make it a strong choice for large-scale, modular architectures.

### 2.4.3. **Adjust the Generated Structure**
After Quasar initialization, ensure the final folder structure matches your plan:
- Verify `src`, `tests`, `docs`, `config`, and `build` directories exist.
- If Quasar created a `router` folder in `src/router`, keep it there for consistency across all repositories.

### 2.4.4. **Commit & Push**
Inside each repository, commit and push the initial Quasar setup:
```bash
git add .
git commit -m "Initialize Quasar project"
git push origin main
```
Repeat for the other repositories.

---

## 2.5. **Add Basic Files to Each Repository**

1. **README.md** (in root or `/docs`):
   - Summarize the purpose of the repository (host or sub-project).
   - Outline how to install dependencies, run development, build, and deploy.
2. **.gitignore**:
   - Ensure `node_modules`, `dist`, `build`, or other generated folders are ignored.
   - Quasar provides a `.gitignore` by default; confirm it meets your needs.
3. **LICENSE** *(Optional)*:
   - Add a license file if the project is open source or has specific licensing requirements.

---

## 2.6. **Git Branching & Collaboration**

1. **Decide** on a branching strategy (e.g., Git Flow or GitHub Flow).  
2. **Protect** the `main` branch to maintain code quality through reviews.  
3. **Create Feature Branches** for new development and open Pull Requests for review.

---

## 2.7. **Summary of Commands for Step 2**

```bash
# Step 2: Multi-Repository Structure Setup

# 1. Create a parent directory and navigate into it
mkdir example-project
cd example-project

# 2. Clone the host repository
git clone https://github.com/YOUR_ORG/example-host.git

# 3. Clone the knowledge sub-project repository
git clone https://github.com/YOUR_ORG/example-knowledge.git

# 4. Clone the administration sub-project repository
git clone https://github.com/YOUR_ORG/example-administration.git

# 5. Initialize Quasar in the host repository
cd example-host
mkdir src
pnpm create quasar@latest
# Follow the interactive Quasar prompts (e.g., Quasar v2, Webpack, TypeScript, Pinia, etc.)
mkdir docs tests config build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-host"
git push origin main

# 6. Repeat the Quasar initialization for the knowledge sub-project
cd ../example-knowledge
pnpm create quasar@latest
# Follow the same prompts
mkdir docs tests config build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-knowledge"
git push origin main

# 7. Repeat for the administration sub-project
cd ../example-administration
pnpm create quasar@latest
# Follow the same prompts
mkdir docs tests config build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-administration"
git push origin main

# 8. Return to the parent directory (optional, if needed)
cd ..
```

> **Notes**:
> - Adjust the repository URLs (`https://github.com/YOUR_ORG/...`) to match your GitHub organization or personal account.  
> - Each sub-project’s `quasar.config.js` should include **Module Federation** settings (detailed in later steps).  
> - Use consistent SCSS variables, theming, and Quasar config to maintain a cohesive UI across projects.

---

## 2.8. **Next Steps**

You now have:

1. **Three GitHub repositories** (host + two sub-projects), each with a Quasar application initialized.  
2. A **consistent folder structure** (`src`, `tests`, `docs`, `config`, `build`).  
3. A **multi-repo strategy** in place for your project.

Continue to **Step 3** where you will:
- Dive deeper into **Quasar configuration**, **router/Pinia** setups, and **Module Federation** specifics,  
- Integrate **Firebase** configurations and **deployment** details,  
- Set up **CI/CD** pipelines using your previously created service account from **Step 1**.

---

### **End of Step 2: Multi-Repository Structure**

You have completed the necessary preparations for a multi-repo Quasar project with **Webpack Module Federation**, **Vue 3**, **Pinia**, and **SCSS**. Proceed to the next step to refine your Quasar setup, routing, state management, and more.