We will focus on establishing a **multi-repository structure** for the host application and sub-projects, organizing folder layouts, and preparing each repository on GitHub. This step assumes you have completed **Step 1 – [Google Cloud & Firebase Setup](https://github.com/lasswellt/playbook-library/wiki/Google-Cloud-&-Firebase-Setup)**, and you have a functioning Firebase project with APIs enabled and a service account ready for CI/CD.

---

## 2.1. **High-Level Architecture**

You’ll have one **host** repository and multiple **sub-project** repositories. For example:

1. **[example-host](https://github.com/lasswellt/pb-example-host)**
2. **[example-knowledge](https://github.com/lasswellt/pb-example-knowledge)**
3. **[example-administration](https://github.com/lasswellt/pb-example-administration)**

Each sub-project is a **Quasar** application that exposes parts of your system via **Module Federation**. The **host app** is responsible for:

- **Global Routing** (directing users to the sub-projects)  
- **Global CSS & Theming** (common styles)  
- **Global Store** (Pinia)  
- **Shared Layouts** (header, sidebar, etc., if needed)

**Why Module Federation?**  
Module Federation (built into **Webpack**) allows you to load and integrate separate, independently built “microfrontends” (sub-projects) into a single host application. This approach is ideal for large-scale apps or multi-tenancy solutions where different teams maintain different parts of the system.

---

## 2.2. **Create Repositories on GitHub**

1. **Navigate** to your GitHub organization (or personal account) where you want to store these projects.
2. **Click on “[New Repository](https://github.com/new)”** and create each repo with the following settings:
   - **Owner**: e.g., your personal or organizational account
   - **Repository Name**: e.g., `example-host`, `example-knowledge`, etc.
   - **Description**: *(Optional)* Provide a short summary.
   - **Visibility**: Choose between public or private.
   - **Initialize** with a README if desired.
   - **Add .gitignore**: Select the **Node** template.
   - **Choose a license**: Select **MIT License**, or another license if required by your organization.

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

5. **Set Up the Local Environment** with the following structure:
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

> **Example Folder Structure** (for `example-host`):

```
example-host/
|─ src/
│  ├─ .quasar
│  ├─ .vscode
│  ├─ node_modules
│  ├─ public
│  ├─ src/
│  │  ├─ assets/
│  │  ├─ boot/
│  │  ├─ components/
│  │  ├─ css/
│  │  ├─ layouts/
│  │  ├─ pages/
│  │  ├─ router/
│  │  ├─ stores/
│  │  ├─ App.vue
│  │  └─ env.d.ts
├─ docs/
│  └─ README.md
├─ tests/
│  ├─ unit/
│  └─ e2e/
├─ config/
│  ├─ firebase.json
│  ├─ quasar.config.js
│  ├─ webpack.config.js
│  └─ ...
├─ build/
│  └─ ...
├─ package.json
└─ ...
```

Repeat a similar structure for each **sub-project** repository (`example-knowledge`, `example-administration`, etc.).

> You can fine-tune the exact file and folder arrangement based on your team’s preferences or existing best practices.

---

## 2.4. **Initialize Quasar in Each Repository**

### 2.4.1. **Install Quasar CLI Globally**

If you haven’t already installed the Quasar CLI in **Step 1**, do so now:

```bash
pnpm add -g @quasar/cli
```

### 2.4.2. **Initialize Quasar in Each Repository**

For each repository, run the following commands using the recommended method:

```bash
# Initialize Quasar in the host repository
cd example-host
pnpm create quasar@latest

# Initialize Quasar in the knowledge sub-project
cd ../example-knowledge
pnpm create quasar@latest

# Initialize Quasar in the administration sub-project
cd ../example-administration
pnpm create quasar@latest
```

During the Quasar setup, follow these steps:

1. **Pick the App with Quasar CLI** option.  
2. **Select Quasar v2** when prompted. (Works with **Vue 3** + `<script setup>`.)
3. **Choose the Quasar App CLI variant**:
   - **Webpack** is chosen for:
     - **Native support for Module Federation**  
     - **Proven track record** and robust ecosystem  
     - **Powerful features** like code-splitting, shared dependency management

> **Why Choose Webpack?**  
> We’re choosing **Webpack** for our multi-project Quasar configuration because it offers native support for **Module Federation**, which is critical to dynamically load and integrate sub-projects (e.g., Knowledge, Administration) into the host application. Webpack’s advanced build capabilities and large ecosystem make it ideal for large-scale, modular architectures.  

4. **Answer the remaining prompts** to align with your project requirements:

    ```text
    ? What would you like to build? » App with Quasar CLI, let's go!
    ? Project folder: ...
    >   src
    ? Pick Quasar version: » Quasar v2 (Vue 3 | latest and greatest) - recommended
    ? Pick script type:
    >   Typescript
    ? Pick Quasar App CLI variant:
    >   Quasar App CLI with Webpack (v4)
    ? Package name: » host (or sub-project name)
    ? Project product name: ...
    ? Project description: ...
    ? Pick a Vue component style:
    >   Composition API with <script setup> - recommended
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

> **Note on Quasar CLI Usage**  
> - If you do not prefer a global installation (`pnpm add -g @quasar/cli`), you can still run Quasar commands locally via `pnpm quasar dev` and `pnpm quasar build`.  
> - Ensure your global PNPM/Yarn/NPM installation is added to your `PATH` to avoid command-not-found errors.

### 2.4.3. **Adjust the Generated Structure**

After initializing Quasar, adjust the folder structure to match your planned layout:

- Ensure that `src`, `tests`, `docs`, `config`, and `build` directories exist as intended.
- If Quasar places certain files (e.g., `router`) in `src/router`, keep them there for consistency across all repositories.

### 2.4.4. **Commit & Push**

After setting up each repository, commit and push the initial setup:

```bash
# Inside each repository (e.g., example-host)
git add .
git commit -m "Initialize Quasar project"
git push origin main
```

Repeat these steps for the **Knowledge** and **Administration** repositories.

---

## 2.5. **Add Basic Files to Each Repository**

1. **README.md** in the root or in `/docs`:
   - Summarize the purpose of the repository (host or sub-project).
   - Outline how to install dependencies, run development servers, build, and deploy.

2. **.gitignore**:
   - Ensure `node_modules`, `dist`, `build`, or other generated folders are ignored.
   - Quasar typically provides a `.gitignore` by default; confirm it meets your requirements.

3. **LICENSE** *(Optional)*:
   - If the project is open source or has specific licensing requirements, add a license file.

---

## 2.6. **Pinia and Router Setup**

### 2.6.1. **Host Repository**

#### **Global Router with Placeholder Routes for Sub-Projects**

The host application manages the **global router** and integrates sub-projects via **Module Federation**. Placeholder routes are defined in the host for dynamic integration with sub-projects.

> **File**: `src/router/index.ts`
```typescript
import { createRouter, createWebHistory } from 'vue-router';

const routes = [
  {
    path: '/',
    component: () => import('layouts/MainLayout.vue'),
    children: [
      { path: '', component: () => import('pages/IndexPage.vue') }
    ],
  },
  {
    // Example route pointing to the "knowledge" sub-project entry
    path: '/knowledge',
    component: () => import('remote/knowledge/App')
  },
  {
    // Example route pointing to the "admin" sub-project entry
    path: '/admin',
    component: () => import('remote/admin/App')
  },
  {
    // Fallback route for unknown paths
    path: '/:catchAll(.*)*',
    component: () => import('pages/ErrorNotFound.vue'),
  },
];

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes,
  scrollBehavior: () => ({ left: 0, top: 0 }),
});

export default router;
```

#### **Global Store (Pinia)**

The host initializes **Pinia** as the global store and optionally registers plugins for cross-cutting concerns like logging or caching.

> **File**: `src/stores/index.ts`
```typescript
import { createPinia } from 'pinia';

const pinia = createPinia();

// Optionally add Pinia plugins here
// pinia.use(SomePiniaPlugin);

export default pinia;
```

#### **Example Store**

An example store for managing **tenant-specific state**:

> **File**: `src/stores/tenant-store.ts`
```typescript
import { defineStore } from 'pinia';

export const useTenantStore = defineStore('tenant', {
  state: () => ({
    tenantId: null as string | null,
    settings: {} as Record<string, unknown>,
  }),
  actions: {
    setTenant(tenantId: string, settings: Record<string, unknown>) {
      this.tenantId = tenantId;
      this.settings = settings;
    },
  },
});
```

#### **Quasar Configuration with Module Federation**

> **File**: `quasar.config.js`
```javascript
import { defineConfig } from '#q-app/wrappers';
// import { Configuration } from 'webpack'; // If you need extra typing
// IMPORTANT: If you get type errors, switch to require():
// const { ModuleFederationPlugin } = require('webpack').container;
import { container } from 'webpack';
const { ModuleFederationPlugin } = container;

/**
 * Adjust the "name" and "remotes"/"exposes" below based on whether
 * this Quasar project is the host or a remote (sub-project).
 * This example shows a "host" configuration that loads remote apps.
 */
export default defineConfig((/* ctx */) => {
  return {
    eslint: {
      warnings: true,
      errors: true,
    },

    boot: [
      'axios',
    ],

    css: [
      'app.scss'
    ],

    extras: [
      'roboto-font',
      'material-icons'
    ],

    build: {
      // Choose your preferred router mode
      vueRouterMode: 'hash',

      esbuildTarget: {
        browser: ['es2022', 'firefox115', 'chrome115', 'safari14'],
        node: 'node20'
      },

      typescript: {
        strict: true,
        vueShim: true
      },

      chainWebpack(chain) {
        chain.plugin('module-federation').use(ModuleFederationPlugin, [
          {
            /**
             * If this is your HOST, name it appropriately.
             * If this is a REMOTE (sub-project),
             * then "name" is the name of the remote, and you would add `exposes`.
             */
            name: 'host',

            /**
             * REMOTES:
             *   - Key: import alias used in your imports
             *   - Value: <remoteName>@<publicUrlOfRemote>/remoteEntry.js
             *
             * Example usage:
             *   import('remoteName/SomeExposedComponent')
             */
            remotes: {
              admin: 'admin@https://admin-yourproject.web.app/remoteEntry.js',
              knowledge: 'knowledge@https://knowledge-yourproject.web.app/remoteEntry.js',
            },

            /**
             * EXPOSES (only needed if this Quasar app is also a remote).
             *
             * For a sub-project:
             *   name: 'admin',
             *   filename: 'remoteEntry.js',
             *   exposes: {
             *     './App': './src/App.vue',
             *   },
             */
            exposes: {
              // './App': './src/App.vue'
            },

            /**
             * SHARED dependencies to avoid duplicates across host/remotes.
             * "singleton: true" is recommended for Vue and key libraries.
             * "eager: true" means they are loaded on startup (no lazy loading).
             */
            shared: {
              vue: { singleton: true, eager: true },
              'vue-router': { singleton: true, eager: true },
              pinia: { singleton: true, eager: true },
            },
          },
        ]);
      },
    },

    devServer: {
      server: { type: 'http' },
      open: true
    },

    framework: {
      config: {},
      plugins: []
    },

    animations: [],

    ssr: {
      prodPort: 3000,
      middlewares: [
        'render'
      ],
      pwa: false
    },

    pwa: {
      workboxMode: 'GenerateSW'
    },

    capacitor: {
      hideSplashscreen: true
    },

    electron: {
      preloadScripts: ['electron-preload'],
      inspectPort: 5858,
      bundler: 'packager',

      builder: {
        appId: 'host'
      }
    },

    bex: {
      extraScripts: []
    }
  };
});

```

### 2.6.2. **Sub-Projects**

#### **Local Router (Optional)**

Each sub-project may define its **own router** for internal navigation. However, the top-level component must be exposed via **Module Federation** to allow the host to integrate the sub-project dynamically.

> **Example**: `example-administration/src/router/index.ts`
```typescript
import { createRouter, createWebHistory } from 'vue-router';

const routes = [
  {
    path: '/',
    component: () => import('layouts/AdminLayout.vue'),
    children: [
      { path: '', component: () => import('pages/AdminList.vue') },
      { path: ':id', component: () => import('pages/AdminDetails.vue') },
    ],
  },
];

const router = createRouter({
  history: createWebHistory(process.env.BASE_URL),
  routes,
});

export default router;
```

#### **Expose Sub-Project via Module Federation**

Ensure the **entry component** is exposed in the sub-project’s **Module Federation configuration** so the host can load it dynamically.

> **File**: `quasar.config.js` *(Admin Sub-Project)*
```javascript
const { defineConfig } = require('@quasar/app-webpack');
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = defineConfig(() => {
  return {
    build: {
      chainWebpack(chain) {
        chain.plugin('module-federation').use(ModuleFederationPlugin, [
          {
            name: 'admin', // Unique name for this sub-project
            filename: 'remoteEntry.js', // The remote module entry
            exposes: {
              './App': './src/App.vue', // Expose the top-level component or relevant entry
            },
            shared: {
              vue: { singleton: true, eager: true },
              'vue-router': { singleton: true, eager: true },
              pinia: { singleton: true, eager: true },
            },
          },
        ]);
      },
    },

    framework: {
      config: {},
      plugins: [],
    },
  };
});
```

> **Notes**:
> - Repeat similar **Module Federation** settings in each sub-project’s `quasar.config.js`, changing only the `name` (e.g., `knowledge`, `admin`) and any needed paths/exposes.  
> - Keep your sub-project’s global styling consistent with the host if you want a uniform look. Place SCSS variables in a shared location or replicate them in each sub-project if necessary.

---

## Summary

- **Host Repository**:
  - Defines a **global router** with placeholder routes for sub-projects  
  - Initializes a **global Pinia store** for shared state management  
  - Configures **Module Federation** as the “container” (or “host”)  

- **Sub-Projects**:
  - May have **local routing** for their own pages/features  
  - Expose a **top-level component** (e.g., `App.vue`) via **Module Federation**  
  - Share dependencies (Vue, Pinia, Vue Router) to reduce bundle sizes

This structure ensures **seamless integration**, **modularity**, and **flexibility** for the multi-repository architecture.

---

## 2.7. **Git Branching & Collaboration**

1. **Decide** on a branching strategy (e.g., Git Flow, GitHub Flow).  
2. **Protect** the `main` branch to enforce code reviews and maintain code quality.  
3. **Create Feature Branches** for new development and open Pull Requests for review.

---

## 2.8. **Summary of Commands for Step 2**

```bash
# Step 2: Multi-Repository Structure Setup

# 1. Create a parent directory and navigate into it
mkdir example-project
cd example-project

# 2. Clone the host repository
git clone https://github.com/YourOrg/example-host.git

# 3. Clone the knowledge sub-project repository
git clone https://github.com/YourOrg/example-knowledge.git

# 4. Clone the administration sub-project repository
git clone https://github.com/YourOrg/example-administration.git

# 5. Initialize Quasar in the host repository
cd example-host
mkdir src
pnpm create quasar@latest
# Follow prompts (Quasar v2, Webpack, TypeScript, Pinia, etc.)
mkdir docs 
mkdir tests 
mkdir config 
mkdir build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-host"
git push origin main

# 6. Repeat the initialization for the knowledge sub-project
cd ../example-knowledge
pnpm create quasar@latest
# Follow the same interactive prompts
mkdir docs tests config build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-knowledge"
git push origin main

# 7. Repeat the initialization for the administration sub-project
cd ../example-administration
pnpm create quasar@latest
# Follow the same prompts
mkdir docs tests config build
mv README.md docs/README.md
git add .
git commit -m "Initialize Quasar project in example-administration"
git push origin main

# 8. Return to the parent directory
cd ..
```

> **Notes**:
> - Adjust the repository URLs (e.g., `https://github.com/YourOrg/...`) to match your GitHub organization or user account.  
> - Each sub-project’s `quasar.config.js` should mirror the **Module Federation** settings in **Section 2.6.2**, exposing the top-level entry.  
> - Ensure you have consistent **SCSS** variables, theming, and Quasar config if you want to maintain a cohesive user experience.

---

## 2.9. **Next Steps**

With **Step 2** completed, you now have:

1. **Three GitHub repositories** (host + two sub-projects), each with Quasar initialized.  
2. A **consistent folder structure** with dedicated directories for `src`, `tests`, `docs`, `config`, and `build`.  
3. The beginnings of a **multi-repo strategy** for your ITSM/PSA system.  
4. Basic router and store setup for the host, referencing sub-project modules via Module Federation.

You are ready to **proceed to Step 3**:  
- Dive deeper into advanced Quasar features, **Module Federation** specifics,  
- Integrate **Firebase** configuration and deployment details,  
- Or continue with **CI/CD** setups using the service account you configured in **Step 1**.

---

### **End of Step 2: Multi-Repository Structure**

This concludes our detailed instructions for structuring and initializing multiple repositories with **Quasar**, **Webpack Module Federation**, **Vue 3**, **Pinia**, and **SCSS**. In the next steps, we will cover advanced Quasar configuration, **Firebase** integration, and deployment strategies that bring your multi-repo system into production.