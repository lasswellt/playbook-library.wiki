This guide assumes you are starting from scratch. We will cover creating a new Google Cloud project, linking it to Firebase, enabling all necessary APIs, setting up a service account, and storing its credentials securely. 

---

# Step 1: Google Cloud & Firebase Setup

## 1.1. **Create or Select a Google Cloud Project**

1. **Sign in** to [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/) with an account that has permissions to create or manage projects.  
2. **Open the Project Selector** by clicking on the drop-down menu at the top-left, to the right side of the "Google Cloud" logo. It might say "Select a project" or show an existing project name.  
3. **Create a new Project** (if you want a fresh environment):
   1. Click **New Project**.
   2. Provide a **Project name** (e.g., **"example-system"**).
   3. (Optional) Select an **Organization** or **No organization**, depending on your workspace setup.
   4. (Optional) Specify a **Location** if needed.
   5. Click **Create** and wait for the project to finish provisioning.

4. **Note the Project ID** (e.g., `example-system-12345`). This ID is often auto-generated, but you can set a custom one if available and not already in use.

5. **Enable Billing** for the new project if prompted. Without billing enabled, some Firebase and Google Cloud services will be restricted.

> **CLI Alternative**: If you prefer using the command line:
   ```bash
   gcloud projects create example-system-12345
   gcloud config set project example-system-12345
   ```
   Make sure you have the [[Google Cloud SDK](https://cloud.google.com/sdk/docs/install)](https://cloud.google.com/sdk/docs/install) installed and configured on your local machine.

---

## 1.2. **Initialize Firebase in the Google Cloud Project**

Next, we associate the newly created Google Cloud project with Firebase services.

1. **Install Firebase CLI** (if you don’t have it):
   ```bash
   npm install -g firebase-tools
   ```
   or 
   ```bash
   npm update -g firebase-tools
   ```
2. **Log in**:
   ```bash
   firebase login
   ```
3. **Link the GCP project to Firebase**:
   ```bash
   firebase projects:addfirebase example-system-12345
   ```
   - This step will upgrade your Google Cloud project to a Firebase project, enabling access to Firebase-specific features.

> **Alternatively**, you can do this via the **Firebase Console**:
  1. Go to [https://console.firebase.google.com/](https://console.firebase.google.com/).
  2. Click **Create a project**.
  3. Click **Add Firebase to Google Cloud project**
  4. Click **Select a Google Cloud Project** and select **`example-system-12345`**.
  5. Confirm Firebase pricing plan
  6. Click **Continue** on the a few things to remember page
  7. (Optional) Enable Google Analytics and click Continue
  8. (Optional) Choose your Google Analytics account (if you don't have one create one)
  9. Click Add Firebase, it will now setup firebase on that project

---

## 1.3. **Enable Required APIs**

A variety of APIs must be enabled for the full ITSM/PSA system, including:

- **Secret Manager**: For storing sensitive configuration such as Firebase keys.
- **Cloud Functions**: (Optional, if you plan to use serverless functions for back-end logic).
- **Firestore**: For the database (recommended "Native mode" for most use cases).
- **App Engine**: Required for certain Firebase or GCP features (e.g., enabling certain background functions or hosting features).
- **Firebase Management**: For deeper integration with the CLI and project administration.

From the **Cloud Console**:

1. Go to **APIs & Services** > **Library**.
2. In the search bar, type each API name (e.g., "Secret Manager API") and click **Enable**.
 - [Secret Manager API](https://console.cloud.google.com/marketplace/product/google/secretmanager.googleapis.com)
 - [Cloud Functions API](https://console.cloud.google.com/apis/library/cloudfunctions.googleapis.com)
 - [Google Cloud Firestore API](https://console.cloud.google.com/apis/library/firestore.googleapis.com)
 - [App Engine Admin API](https://console.cloud.google.com/apis/library/appengine.googleapis.com)
 - [Firebase Management API](https://console.cloud.google.com/apis/library/firebase.googleapis.com)

Or **via CLI** (recommended for speed):

```bash
gcloud services enable \
  secretmanager.googleapis.com \
  cloudfunctions.googleapis.com \
  firestore.googleapis.com \
  appengine.googleapis.com \
  firebase.googleapis.com
```

---

## 1.4. **Configure Firestore**

1. **In the [Firebase Console](https://console.firebase.google.com/)**, go to **Build** > **Firestore Database**.
2. Click **Create Database**.
3. Choose a Database ID (I usually just leave as default)
4. Choose a **Cloud Firestore location** close to your main user base.
5. Choose **Start in production mode**, you can use test mode but the database is fully open
6. Click **Create**.

> **CLI Note**:  
   ```bash
   firebase firestore:enable
   ```
   This command configures Firestore in your project. (You might still need to finalize settings in the console, especially region selection.)

---

## 1.5. **Create a Service Account for CI/CD**

To automate deployments (e.g., using GitHub Actions), we create a dedicated **service account** with limited permissions.

1. **Go to the** [[IAM & Admin > Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts)](https://console.cloud.google.com/iam-admin/serviceaccounts) **in the Cloud Console**.
2. Select a project if not already selected 
3. Click **Create Service Account**.
   - **Name**: e.g., `github-actions-sa`
   - **ID**: e.g., `github-actions-sa@example-system-12345.iam.gserviceaccount.com`; leave default typically
   - **Description**: add a description here, something like `sa for github actions automations`
   - Click **Create and Continue**
3. **Grant this service account access to project (optional)**:
   - **Secret Manager Secret Accessor** (to read secrets from Secret Manager).
   - **Firebase Hosting Admin** or **Owner** (or whichever minimal set of roles your deployment needs).
   - (Optional) **Storage Admin** if you need to handle files in Cloud Storage.
   - (Optional) **Cloud Functions Developer** if deploying functions.
   - Click **Continue**
4. **Grant users access to this service account (optional)**:
   - You only need to do this if you have other users that you want to have access to this service account.
   - Click **Done**
5. Click on the newly created service account
6. Click **Keys**
   - Click **Add Key**
   - Click **Create a new key**
   - Choose **JSON** and click **Create**
   - Your key file has downloaded

> **CLI Alternative**:
   ```bash
   gcloud iam service-accounts create github-actions-sa \
       --display-name="GitHub Actions Service Account"

   gcloud projects add-iam-policy-binding example-system-12345 \
       --member="serviceAccount:github-actions-sa@example-system-12345.iam.gserviceaccount.com" \
       --role="roles/secretmanager.secretAccessor"

   gcloud iam service-accounts keys create ./gcloud-key.json \
       --iam-account=github-actions-sa@example-system-12345.iam.gserviceaccount.com
   ```

---

## 1.6. **Store the Service Account Key Securely**

**Never commit the key to your repository.** Instead, add it as a **secret** in GitHub:

1. **Go to your GitHub repository** settings:  
   **Settings** > **Security** > **Secrets and variables** > **Actions** > **New repository secret**.
   - `https://github.com/{username}/{repository}/settings/secrets/actions`
2. **Name the secret**, for example:  
   - `GCLOUD_SERVICE_ACCOUNT_KEY`
3. **Paste the entire JSON content** of `gcloud-key.json` into the secret value.

Later, in your GitHub Actions workflow, you’ll reference this secret to authenticate with Google Cloud (e.g., `echo "${{ secrets.GCLOUD_SERVICE_ACCOUNT_KEY }}" > $GOOGLE_APPLICATION_CREDENTIALS`).

---

## 1.7. **Optional: Configure App Engine**

If your system or Firebase project requires App Engine (e.g., for certain features like region-bound tasks, or older real-time DB triggers), you can set that up:

```bash
gcloud app create --region=us-central
```

This is optional unless your architecture demands it.

---

## 1.8. **Verification & Housekeeping**

- **Check IAM** in the [[Cloud Console IAM page](https://console.cloud.google.com/iam-admin/iam)](https://console.cloud.google.com/iam-admin/iam). Confirm the service account and roles are correct.  
- **Review Billing** on the [[Billing page](https://console.cloud.google.com/billing)](https://console.cloud.google.com/billing) to ensure you have a valid billing account attached.  
- **Confirm Project** with the CLI:
  ```bash
  gcloud config get-value project
  ```
  If it doesn’t match, run:
  ```bash
  gcloud config set project example-system-12345
  ```


> To change projects in the Google Cloud CLI (`gcloud`), use the following command:

> ```bash
> gcloud config set project [PROJECT_ID]
> ```

> ### Example:
> If your project ID is `my-cool-project`, run:
> ```bash
> gcloud config set project my-cool-project
> ```

> ### Verify Current Project:
> To confirm the active project, run:
> ```bash
> gcloud config get-value project
> ```

> ### List Available Projects:
> To view all projects you have access to, run:
> ```bash
> gcloud projects list
> ```

> This ensures you're working in the correct project context for subsequent `gcloud` commands.

---

## 1.9. **Summarized Command List**

For reference, here’s a condensed version of the CLI commands used in **Step 1**:

```bash
# 1. Install necessary CLI tools:
npm install -g firebase-tools
gcloud components install app-engine-java # if needed for some app engine features

# 2. Create/Select a GCP project:
gcloud projects create example-system-12345
gcloud config set project example-system-12345

# 3. Link GCP project to Firebase:
firebase login
firebase projects:addfirebase example-system-12345

# 4. Enable Required APIs:
gcloud services enable \
  secretmanager.googleapis.com \
  cloudfunctions.googleapis.com \
  firestore.googleapis.com \
  appengine.googleapis.com \
  firebase.googleapis.com

# 5. Initialize Firestore (also can do via console):
firebase firestore:enable

# 6. Create a Service Account:
gcloud iam service-accounts create github-actions-sa \
  --display-name="GitHub Actions Service Account"

# 7. Grant Roles:
gcloud projects add-iam-policy-binding example-system-12345 \
  --member="serviceAccount:github-actions-sa@example-system-12345.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

# (Add other roles as needed for hosting, etc.)
# e.g., roles/firebasehosting.admin or roles/owner

# 8. Create a key for the Service Account:
gcloud iam service-accounts keys create ./gcloud-key.json \
  --iam-account=github-actions-sa@example-system-12345.iam.gserviceaccount.com

# 9. (Optional) Create App Engine (if needed):
gcloud app create --region=us-central
```

---

## 1.10. **Next Steps**

With **Step 1** complete, you have:

- A **Google Cloud project** with **Firebase** integration.  
- **Firestore** enabled in native mode.  
- A **service account** with appropriate IAM roles to handle secrets and (optionally) deployments.  
- **APIs** enabled for secrets, hosting, Firestore, etc.

You’re now ready to **proceed to Step 2**: Multi-Repository Structure & Project Initialization, where you’ll set up your Vue/Quasar projects in separate GitHub repositories, configure them for Module Federation, and eventually tie them together with GitHub Actions for CI/CD.

---

### **End of Step 1: Google Cloud & Firebase Setup**

This completes the overly detailed breakdown for preparing your Google Cloud and Firebase environment. Proceed with confidence that your project is now properly staged for development, security, and future deployment.