# **CS 651: Web Systems, Fall 2024**  
### **Exercise using Software as a Service: Google Cloud Vision API**  
**Group 3**  
- **Daipayan Hati**  
- **Swaraj Bangar**  
- **Siddhesh Bakre**  

---

### **AI Image Label Detection**  
**Application URL**: [https://sass-439608.wn.r.appspot.com/](https://sass-439608.wn.r.appspot.com/)

---

## **Overview**  
This project leverages the **Google Cloud Vision API** to analyze user-uploaded images and generate descriptive labels based on their content. Developed using **Node.js**, the application provides a user-friendly web interface for image uploads. Once an image is uploaded, it is processed by the Vision API, which returns labels like objects, scenes, and other details, along with confidence scores.  
The application is hosted on **Google App Engine**, ensuring automatic scalability, efficient request handling, and smooth integration with Google Cloud services.

---

## **Source Code**

### **Backend (App.js - Node.js + Express):**  
![App.js Code](https://github.com/user-attachments/assets/8603d0f3-6a98-4f83-8b59-6e85c4ce9ffe)

### **Form (index.html):**  
![index.html Code](https://github.com/user-attachments/assets/3f1be0ff-46eb-42af-a502-885300a01bc8)

### **App Deployment Using Google Cloud:**  
![Google Cloud Deployment](https://github.com/user-attachments/assets/21c7b4a8-936d-4e0a-a1ac-632eb4fe8130)

### **Google Cloud Vision API in Action:**  
![Google Cloud Vision API](https://github.com/user-attachments/assets/85f7dd44-a646-492b-b872-048550f1bc6c)

### **Output Examples:**  
![Output Example 1](https://github.com/user-attachments/assets/89a13024-fab0-4065-8184-f3f45398ac06)  
![Output Example 2](https://github.com/user-attachments/assets/d4425df8-17b5-47fe-93c5-6516316ba581)

### **Google Cloud Platform (App Engine Dashboard):**  
![App Engine Dashboard](https://github.com/user-attachments/assets/55d09b82-cd0e-443e-a047-fbf45f9395f8)

---

## **Explanation of Code**

### **Project Setup:**  
1. Create a directory for the project.  
2. Initialize the project using `npm init`.  
3. Install the necessary dependencies:
   - **express**: For building the web server.
   - **multer**: For handling file uploads.
   - **@google-cloud/vision**: For integrating with the Google Cloud Vision API.
   - **Google Cloud Storage**: For storing images.

### **Backend Code:**  
The backend, written in **Node.js**, handles:
- Image uploads via a form. Uploaded images are saved to a **Google Cloud Storage bucket**.
- **Multer** is configured to use `memoryStorage`, keeping images in memory before uploading them to the bucket.
- Once uploaded, images are processed by the **Google Cloud Vision API** for label detection.
- The detected labels, like objects and scenes, are returned as a **JSON response** and displayed to the user.

### **Frontend Code:**  
The frontend consists of a simple **HTML form** that allows users to upload images:
- The form sends the image to the server via a **POST** request.
- JavaScript is used to display the labels detected from the image.

### **Google App Engine Configuration:**  
To deploy the application on **Google App Engine**:
1. Create an `app.yaml` file specifying the runtime (Node.js) and other deployment settings (e.g., static file paths, scaling configurations).

### **Deployment Process:**  
Deploy the project using **Google Cloud SDK** by running the following command:  
```bash
gcloud app deploy



State of system: Fully Working