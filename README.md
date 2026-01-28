# Visual Register – Multimodal Image Captioning & Annotation Tool

Visual Register is an end-to-end image analysis pipeline combining a Flask backend
(BLIP + NVIDIA DAM-3B) with a browser-based annotation UI. 

## Setup Instructions

Google Colab - Free T4 GPU + High RAM

This project is designed to run the backend inside Google Colab using a free NVIDIA T4 GPU with High RAM and the UI locally in your browser.

---

## 1. Open the Backend Notebook

Open the file:

Visual_Register_Backend.ipynb

in Google Colab.

---

## 2. Enable GPU and High RAM

In Colab:

1. Go to Runtime -> Change runtime type  
2. Set:  
   - Hardware accelerator: GPU  
   - GPU type: T4  
3. Enable High RAM.

---

## 3. Set Your Ngrok Token

1. In Colab, click the **🔑 key icon** in the left sidebar (Secrets)
2. Click **"+ Add new secret"**
3. Set:
   - Name: `NGROK`
   - Value: `YOUR_NGROK_AUTHTOKEN_HERE`
4. Toggle **"Notebook access"** ON

This will save your token securely for future sessions.

---

## 4. Run the Backend Notebook

Run all cells in `Visual_Register_Backend.ipynb`.

When the server starts, it prints:


Backend URL: https://xxxxx-yyyy.ngrok-free.app

Analyze endpoint (BLIP/DAM): https://xxxxx-yyyy.ngrok-free.app/analyze

OmniParser endpoint: https://xxxxx-yyyy.ngrok-free.app/analyze_omniparser


**Copy the "Backend URL"** (the first line).

---

## 5. Configure the UI


Open the file:

UI_Visual_Register.html

Find line 580:
```javascript
const BACKEND_URL = 'https://nonfelicitous-reasonedly-cadence.ngrok-free.dev';
```

**Paste your Backend URL** here (replace the entire URL).

### Example:

If Colab shows:
```
Backend URL: https://abc123-xyz.ngrok-free.app
```

Then update the HTML to:
```javascript
const BACKEND_URL = 'https://abc123-xyz.ngrok-free.app';
```

⚠️ **Important: Use the "Backend URL" line, NOT the endpoint lines.**

---

## 6. Open the UI

Open the file:

UI_Visual_Register.html

in your browser.

Upload images. The UI will automatically communicate with the backend running in Colab.

---

# Using the Visual Register UI

## A. Model Annotation Mode (Auto-Caption and Auto-Coding)

For automatic model-based annotation:

1. Select the model first (BLIP or DAM).  
   You must select the model before uploading any image.  
2. Click "Load Your Dataset".  
3. Upload your images.  
4. Each image will be processed by the backend and automatically:  
   - Captioned  
   - Coded across all visual dimensions    
5. Export your dataset as CSV or JSON.

---

## B. Manual Annotation Mode (Demo Data)

If you want to manually code example images:

1. Click "Use Demo Data".  
2. The UI will load the built-in demo images.

Demo images must be included:

```
Images/
    demo1.jpg
    demo2.jpg
```

Update the UI file so it knows where the demo images are located:

```javascript
appState.images = [
    { name: 'Demo 1', url: 'Images/demo1.jpg' },
    { name: 'Demo 2', url: 'Images/demo2.jpg' }
];
```

---

You are now ready to use Visual Register.

   
