 Step 1: Download kubectl.exe
  Option 1 — via PowerShell (recommended)

Open PowerShell (as Administrator) and run:
curl.exe -LO "https://dl.k8s.io/release/v1.31.0/bin/windows/amd64/kubectl.exe"

👉 This downloads the latest stable version (v1.31.0) into your current folder

📁 Step 2: Move kubectl.exe to a permanent location

Choose one of these common locations:

C:\Program Files\Kubernetes\

or C:\Windows\System32\

##If you don’t have a Kubernetes folder yet:

* Create it manually (C:\Program Files\Kubernetes)

   Move the downloaded kubectl.exe file there.

   You can move it using File Explorer or by PowerShell:
Move-Item .\kubectl.exe "C:\Program Files\Kubernetes\kubectl.exe"

⚙️ Step 3: Add the folder to your PATH

Press Win + R, type sysdm.cpl, press Enter

Go to Advanced → Environment Variables

Under System variables, find and select Path → click Edit

Click New and add:
C:\Program Files\Kubernetes

Click OK on all dialogs.

🔁 Step 4: Restart Git Bash or PowerShell

Close all open terminals, then reopen Git Bash.

Now check again:
kubectl version --client

Client Version: v1.31.0
Kustomize Version: v5.3.0
======================================



Optional Check

Run: which kubectl

It should return :
/c/Program Files/Kubernetes/kubectl.exe



