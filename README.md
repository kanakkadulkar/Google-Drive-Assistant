# WhatsApp-Driven Google Drive Assistant 🤖

![Status](https://img.shields.io/badge/status-work_in_progress-yellow)

This project is an n8n workflow designed to manage Google Drive files using simple commands sent from WhatsApp.

## Objective

The goal is to create a personal assistant that can perform file operations like listing, moving, deleting, and summarizing documents in a Google Drive folder, all triggered by a WhatsApp message.

### Planned Features

* **`LIST /folder`** - See all files in a specific folder.
* **`MOVE /file.pdf /destination_folder`** - Move a file to another folder.
* **`DELETE /file.pdf`** - Safely delete a file with confirmation.
* **`SUMMARY /folder`** - Get AI-powered summaries of documents.

### Core Technologies

* **n8n** (for workflow automation)
* **Docker** (for running n8n locally)
* **Twilio** (as the WhatsApp API gateway)
* **Google Drive API**
* **OpenAI API**

---

## Prerequisites

Before you begin, ensure you have the following:
* Docker Desktop installed and running.
* Accounts for Twilio, Google Cloud Platform, and OpenAI.
* All necessary API Keys and Credentials gathered.

---

## Local Development Setup

These steps will get the n8n instance running on your local machine.

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/kanakkadulkar/Google-Drive-Assistant.git
    
    ```

2.  **Configure Environment Variables**
    * Create a file named `.env` by making a copy of `.env.sample`.
    * Open the `.env` file and fill in your secret API keys and credentials.

3.  **Run the n8n Container**
    * Make sure Docker Desktop is running.
    * Open your terminal and run the following command:
    ```bash
    docker-compose up -d
    ```

4.  **Configure n8n**
    * Open your web browser and navigate to `http://localhost:5678`.
    * Set up your n8n owner account.
    * Go to the **Credentials** section and add your credentials for Google, Twilio, and OpenAI.
    * Create a new workflow and **import** the `whatsapp-drive-workflow.json` file.
    * Connect the nodes to the credentials you just created.

---

## 🚧 Current Status & Known Issues

This project is currently in the **local development phase**. The core workflow logic for handling commands can be built and tested within the local n8n instance.

**Known Blocker:**
* Connecting the live WhatsApp service via Twilio requires exposing the local n8n instance to the internet. The standard tool for this, **ngrok**, is currently not working on the development machine. Therefore, end-to-end testing with WhatsApp is paused.

### How to Test Locally (Without a Webhook)

You can still build and test the logic of your workflow without a working webhook.

1.  **Add a Manual Trigger:** Temporarily add a `Start` node to the beginning of a branch you want to test (e.g., connect it to your `Find Folder` node).
2.  **Simulate Input:** Use a `Set` node after the `Start` node to manually create the data that would normally come from your `Parse Command` node. For example, to test the `LIST` command, you can set a `path` property.
3.  **Execute Manually:** Click the "Execute Node" (play button) on the `Set` node to run only that branch of the workflow.
4.  **Check the Output:** You can then check the output of each subsequent node to make sure your logic is working correctly.