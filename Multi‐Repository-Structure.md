We will focus on establishing a **multi-repository structure** for the host application and sub-projects, organizing folder layouts, and preparing each repository on GitHub. This step assumes you have completed **Step 1 - [Google Cloud & Firebase Setup](https://github.com/lasswellt/playbook-library/wiki/Google-Cloud-&-Firebase-Setup)**, and you have a functioning Firebase project with APIs enabled and a service account ready for CI/CD.

---

# Step 2: Multi-Repository Structure

## 2.1. **High-Level Architecture**

You’ll have one **host** repository and **sub-project** repositories, for example:

1. **[example-host](https://github.com/lasswellt/pb-example-host)**  
3. **[example-knowledge](https://github.com/lasswellt/pb-example-knowledge)**  
4. **[example-administration](https://github.com/lasswellt/pb-example-administration)**

Each sub-project is a Quasar application that exposes parts of your system (via **Module Federation**). The host app is responsible for:

- **Global Routing** (directing users to the sub-projects)  
- **Global CSS & Theming** (common styles)  
- **Global Store** (Pinia or Vuex)  
- **Shared Layouts** (header, sidebar, etc. if needed)  

---

## 2.2. **Create Repositories on GitHub**

1. **Navigate** to your GitHub organization (or personal account) where you want to store these projects.  
2. **Click on “[New Repository](https://github.com/new)”** and create each repo:
   - **Owner**: e.g., your personal or organizational account
   - **Repository Name**: e.g., `example-host`, `example-knowledge`, etc.
   - **Description**: (Optional) Provide a short summary.
   - **Visibility**: Choose between public or private.
   - **Initialize** with a README if desired.
   - **Add .gitignore** template of **Node**
   - **Choose a license**, choose **MIT License**

3. **Create** folder for all your repositories part of this project **locally**:
   ```bash
   mkdir example-project
   cd example-project
   ```

4. **Clone** each newly created repository **locally**:
   ```bash
   # Example for the host:
   git clone https://github.com/YOUR_ORG/example-host.git

   # Example for knowledge:
   git clone https://github.com/YOUR_ORG/example-knowledge.git

   # ...and so on for administration
   ```

4. **Set up** your local environment for each repository. They are all in a common parent folder now:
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
/src       # Main source code (Vue components, Quasar pages, etc.)
/docs      # Markdown documentation
/tests     # Unit and E2E tests
/config    # Configuration files (Firebase, Webpack, etc.)
/build     # Output build artifacts or CI/CD scripts
```
> **commands** to create folders:

```bash
mkdir src
mkdir docs
mv .\README.md .\docs
mkdir tests
mkdir config
mkdir build
cd ..

```

> **Example** (for `example-host`):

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
│  ├─ quasar.conf.js (or quasar.config.js)
│  ├─ webpack.config.js
│  └─ ...
├─ build/
│  └─ ...
├─ package.json
└─ ...
```

Repeat a similar structure for each **sub-project** repo (`example-knowledge`, etc.). 

> You can fine-tune the exact file/folder arrangement based on your team’s preferences or existing best practices.

---

## 2.4. **Initialize Quasar in Each Repository**

### 2.4.1. **Install Quasar CLI Globally**

If you haven’t already done this from Step 1:
```bash
pnpm add -g @quasar/cli
```

### 2.4.2. **Inside each repository**, run:
```bash
cd example-host
pnpm create quasar
```
- **Answer** Quasar’s prompts (Vue 3, Vite vs. Webpack, Pinia vs. Vuex, etc.) in line with your preferences.

```text
? What would you like to build? » - Use arrow-keys. Return to submit.
>   App with Quasar CLI, let's go! - spa/pwa/ssr/bex/electron/capacitor/cordova
? Project folder: ... 
>   src
? Pick Quasar version: » - Use arrow-keys. Return to submit.
>   Quasar v2 (Vue 3 | latest and greatest) - recommended
? Pick script type:
>   Typescript
? Pick Quasar App CLI variant:
>   Quasar App CLI with Webpack (v4)
? Package name: » host (or whatever you want to call the package)
? Project product name: (must start with letter if building mobile apps) » host
? Project description: » host project
? Pick a Vue component style:
>   Composition API with <script setup> - recommended
? Pick your CSS preprocessor:
>   Sass with SCSS syntax
    Sass with indented syntax
    None (the others will still be available)
? Check the features needed for your project: »
(*)   Linting (ESLint)
(*)   State Management (Pinia)
(*)   axios
( )   vue-i18n
? Add Prettier for code formatting? ... yes
? Install project dependencies? (recommended) » - Use arrow-keys. Return to submit.
>   Yes, use pnpm
```

> We’re choosing Webpack for this multi-project Quasar configuration because it offers native support for Module Federation, which is critical to dynamically load and integrate sub-projects (like Knowledge, and Administration) into the host application. Webpack's proven track record, robust ecosystem, and advanced build capabilities make it ideal for handling complex, modular architectures like our multi-repository setup. Additionally, its powerful code-splitting, shared dependency management, and flexibility ensure optimal performance and maintainability for an enterprise-scale, multi-tenant system.

### 2.4.3. **Adjust the generated structure** to match your desired layout:
- Move or rename folders so that `src`, `tests`, `docs`, `config`, and `build` exist as you planned.
- For example, if Quasar places `router` in `src/router`, keep it there. If you want it in `src/router`, just confirm that’s consistent across all repos.

### 2.4.4. **Commit & Push**:
```bash
git add .
git commit -m "Initialize Quasar project"
git push origin main
```

Repeat for **Knowledge**, and **Administration** repositories.

---

## 2.5. **Add Basic Files to Each Repository**

1. **README.md** in the root or in `/docs`:
   - Summarize the purpose of the repository (host or sub-project).  
   - Outline how to install dependencies, run dev, build, and deploy.

2. **.gitignore**:
   - Ensure `node_modules`, `dist`, `build`, or other generated folders are ignored.
   - Quasar typically provides a `.gitignore` by default, but confirm it meets your requirements.

3. **LICENSE** (optional):
   - If the project is open source or has a specific license requirement, add a license file.

---

## 2.6. Pinia and Router Setup

### **2.6.1. Host Repo**

#### **Global Router with Placeholder Routes for Sub-Projects**

The host application manages the **global router** and integrates sub-projects via **Module Federation**. Placeholder routes are defined in the host for dynamic integration with sub-projects.

**File: `src/router/index.ts`**
```typescript
import { defineRouter } from '#q-app/wrappers';
import {
  createMemoryHistory,
  createRouter,
  createWebHashHistory,
  createWebHistory,
} from 'vue-router';

const routes = [
  {
    path: '/',
    component: () => import('layouts/MainLayout.vue'),
    children: [{ path: '', component: () => import('pages/IndexPage.vue') }],
  },
  { path: '/knowledge', component: () => import('remote/knowledge/App') },
  { path: '/admin', component: () => import('remote/admin/App') },

  // Fallback route for unknown paths
  {
    path: '/:catchAll(.*)*',
    component: () => import('pages/ErrorNotFound.vue'),
  },
];

export default defineRouter(function () {
  const createHistory = process.env.SERVER
    ? createMemoryHistory
    : process.env.VUE_ROUTER_MODE === 'history'
    ? createWebHistory
    : createWebHashHistory;

  const Router = createRouter({
    scrollBehavior: () => ({ left: 0, top: 0 }),
    routes,
    history: createHistory(process.env.VUE_ROUTER_BASE),
  });

  return Router;
});
```

#### **Global Store (Pinia)**

The host initializes **Pinia** as the global store and optionally registers plugins for cross-cutting concerns like logging or caching.

**File: `stores/index.ts`**
```typescript
import { defineStore } from '#q-app/wrappers';
import { createPinia } from 'pinia';

declare module 'pinia' {
  export interface PiniaCustomProperties {
    // Define custom properties here if needed
  }
}

export default defineStore(() => {
  const pinia = createPinia();

  // Optionally add Pinia plugins here
  // pinia.use(SomePiniaPlugin);

  return pinia;
});
```

#### **Example Store**

An example store for managing **tenant-specific state**:

**File: `stores/tenant-store.ts`**
```typescript
import { defineStore } from 'pinia';

export const useTenantStore = defineStore('tenant', {
  state: () => ({
    tenantId: null,
    settings: null,
  }),
  actions: {
    setTenant(tenantId: string, settings: Record<string, unknown>) {
      this.tenantId = tenantId;
      this.settings = settings;
    },
  },
});
```

**File: `quasar.config.js`**

```javascript
/* eslint-disable @typescript-eslint/no-var-requires */

import { defineConfig } from '#q-app/wrappers';
import { ModuleFederationPlugin } from 'webpack';

export default defineConfig((/* ctx */) => {
  return {
    eslint: {
      warnings: true,
      errors: true,
    },

    boot: [
      'axios', // Pre-existing boot files
      // Add other boot files if needed
    ],

    css: [
      'app.scss', // Ensure this matches your global styles
    ],

    extras: [
      'roboto-font', 
      'material-icons', // Keep or modify based on project needs
    ],

    build: {
      vueRouterMode: 'history', // Using history mode for cleaner URLs

      esbuildTarget: {
        browser: ['es2022', 'firefox115', 'chrome115', 'safari14'],
        node: 'node20',
      },

      typescript: {
        strict: true,
        vueShim: true,
      },

      chainWebpack(chain) {
        chain.plugin('module-federation').use(ModuleFederationPlugin, [
          {
            name: 'host',
            remotes: {
              tickets: 'tickets@https://tickets-yourproject.web.app/remoteEntry.js',
              knowledge: 'knowledge@https://knowledge-yourproject.web.app/remoteEntry.js',
              admin: 'admin@https://admin-yourproject.web.app/remoteEntry.js',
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

    devServer: {
      server: {
        type: 'http',
      },
      open: true, // Opens the browser on start
    },

    framework: {
      config: {
        // Add framework-wide config if needed
      },
      plugins: [
        // Add Quasar plugins as necessary
      ],
    },

    animations: [], // Keeping animations minimal; update if needed

    ssr: {
      prodPort: 3000,
      middlewares: ['render'], // Keep as is
    },

    pwa: {
      workboxMode: 'GenerateSW', // Default setup for PWA
    },

    capacitor: {
      hideSplashscreen: true,
    },

    electron: {
      preloadScripts: ['electron-preload'],
      inspectPort: 5858,
      bundler: 'packager',

      builder: {
        appId: 'host',
      },
    },

    bex: {
      extraScripts: [],
    },
  };
});
```

### **2.6.2. Sub-Projects**

#### **Local Router (Optional)**
Each sub-project may define its **own router** for internal navigation. However, the top-level component must be exposed via **Module Federation** to allow the host to integrate the sub-project dynamically.

**Example Sub-Project Router (`admin/src/router/index.ts`):**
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

export default createRouter({
  history: createWebHistory(),
  routes,
});
```

#### **Expose Sub-Project via Module Federation**
Ensure the **entry component** is exposed in the sub-project’s **Module Federation configuration**:

**File: `quasar.config.js` (Admin Sub-Project)**
```javascript
import { defineConfig } from '#q-app/wrappers';
import { ModuleFederationPlugin } from 'webpack';

export default defineConfig(() => {
  return {
    build: {
      chainWebpack(chain) {
        chain.plugin('module-federation').use(ModuleFederationPlugin, [
          {
            name: 'admin', // Unique name for this sub-project
            filename: 'remoteEntry.js', // Filename for the remote module
            exposes: {
              './App': './src/App.vue', // Top-level entry point exposed for the host
            },
            shared: {
              vue: { singleton: true, eager: true }, // Shared Vue instance
              'vue-router': { singleton: true, eager: true }, // Shared Vue Router
              pinia: { singleton: true, eager: true }, // Shared Pinia state management
            },
          },
        ]);
      },
    },

    // Add any other admin-specific configurations
    framework: {
      config: {},
      plugins: [],
    },
  };
});

```

## Summary

- **Host Repo**:
  - Defines a **global router** with dynamic placeholder routes for sub-projects.
  - Initializes a **global Pinia store** for shared state management.
- **Sub-Projects**:
  - May have a **local router** for internal navigation.
  - Must expose a **top-level component** (e.g., `App.vue`) via **Module Federation** for host integration.

This structure ensures seamless integration, modularity, and flexibility for the multi-repository architecture.

---

## 2.7. **Git Branching & Collaboration**

1. **Decide** on a branching strategy (e.g., Git Flow, GitHub Flow).
2. **Protect** the `main` or `master` branch if you want to enforce code review.
3. **Create Feature Branches** for new developments and open Pull Requests for review.

---

## 2.8. **Summary of Commands for Step 2**

```bash
# Example: Create & clone the "example-host" repository on GitHub:
# 1) On GitHub, create a new repo: "example-host"
# 2) Clone locally:
git clone https://github.com/YourOrg/example-host.git

# Initialize Quasar inside the new repo:
cd example-host
quasar create .

# Follow Quasar prompts, then reorganize if necessary:
mkdir docs tests config build
mv quasar.conf.js config/quasar.conf.js  # if you want it in /config
# Adjust your file references accordingly

# Commit & push
git add .
git commit -m "Initialize Quasar project in example-host"
git push origin main

# Repeat similarly for example-knowledge, and example-administration
```

---

## 2.9. **Next Steps**

With **Step 2** done, you now have:

1. Four GitHub repositories (host + sub-projects), each with Quasar initialized.  
2. A consistent folder structure with dedicated directories for `src`, `tests`, `docs`, `config`, and `build`.  
3. The beginnings of a multi-repo strategy for your ITSM/PSA system.  
4. Basic router/store setup for the host, referencing sub-project modules (to be further fleshed out in Step 5 with Module Federation configuration).

You are ready to **proceed to Step 3: Quasar Project Initialization** in even deeper detail, or, if you already performed much of the Quasar initialization in Step 2, you’ll move on to the next big step—**Firebase configuration**, **Module Federation** specifics, and advanced deployment setups.

---

### **End of Step 2: Multi-Repository Structure**

This completes our overly detailed instructions for structuring and initializing multiple repositories for your host and sub-projects. In the next step, we will dive deeper into **advanced Quasar configuration** (if needed), or move on to **Module Federation** and **Firebase** integration in each repository.