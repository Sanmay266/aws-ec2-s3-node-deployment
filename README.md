---

# ✅ **FULL README.md**

```markdown
# AWS Project 1 – EC2 + S3 + Node.js Deployment

This project demonstrates how to deploy a Node.js application on an AWS EC2 instance and integrate media assets hosted on Amazon S3. It is developed as part of the Internship Studio AWS Training Program and showcases essential AWS cloud deployment skills.

---

## ✅ Project Overview

This project hosts a styled completion page on a Node.js server running on an EC2 instance.  
The page displays:

- Your name  
- A congratulatory message  
- A career guidance section  
- A horizontal scrolling gallery of three images stored in an S3 bucket  

This covers foundational AWS skills involving compute (EC2), storage (S3), networking, and deployment.

---

## ✅ Features

- ✅ Deploy a Node.js server on AWS EC2  
- ✅ Upload images to S3 and make them publicly accessible  
- ✅ Integrate S3 image URLs into HTML  
- ✅ Serve a fully styled frontend page from EC2  
- ✅ Configure security groups for port 80  
- ✅ Run Node.js on startup using PM2  
- ✅ Demonstrate end-to-end cloud hosting  

---

## ✅ Technologies Used

- **AWS EC2**
- **AWS S3**
- **Node.js**
- **Express.js**
- **HTML5, CSS3**
- **SSH & SCP**
- **PM2 Process Manager (optional)**

---

## ✅ Folder Structure

```

aws_project1/
│── app.js
│── completion.html
│── package.json
│── package-lock.json
├── .gitignore
└── README.md

````

---

## ✅ How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
````

2. Install dependencies:

   ```bash
   npm install
   ```
3. Start the application:

   ```bash
   node app.js
   ```
4. Visit:

   ```
   http://localhost:80/
   ```

---

## ✅ AWS EC2 Deployment Instructions

### **1. Launch an EC2 Instance**

* Ubuntu 24.04 AMI
* Instance type: t2.micro or t3.micro
* Create a key pair (`.pem`)
* Configure security group:

  * Allow HTTP (port 80)
  * Allow SSH (port 22)

### **2. SSH into the Instance**

```bash
ssh -i "your-key.pem" ubuntu@<EC2-PUBLIC-IP>
```

### **3. Install Node.js and npm**

```bash
sudo apt update
sudo apt install nodejs npm -y
node -v
npm -v
```

### **4. Upload Your Project**

From your local machine:

```bash
scp -i "your-key.pem" aws_project1.zip ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

### **5. Unzip & Install Dependencies**

```bash
unzip aws_project1.zip
cd aws_project1
npm install
```

### **6. Start the Server**

```bash
sudo node app.js
```

Visit:

```
http://<EC2-PUBLIC-IP>/
```

---

## ✅ Keeping the Application Running (PM2)

```bash
sudo npm install -g pm2
pm2 start app.js --name aws_project1
pm2 save
pm2 startup
```

PM2 ensures your server stays alive even after closing SSH.

---

## ✅ AWS S3 Bucket Setup Instructions

### **1. Create an S3 Bucket**

* Choose the same region as EC2
* Uncheck “Block All Public Access”

### **2. Upload Your Image Files**

Upload the three required images.

### **3. Make Images Public**

Add this bucket policy (replace `<BUCKET-NAME>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForImages",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<BUCKET-NAME>/*"
    }
  ]
}
```

### **4. Use the S3 Object URLs in Your HTML**

Each uploaded image provides a public URL like:

```
https://<BUCKET-NAME>.s3.<REGION>.amazonaws.com/image1.jpg
```

Insert these URLs into the `<img>` tags inside `completion.html`.

---

## ✅ Required Screenshots for Submission

Your submission must include:

### ✅ **Screenshot 1: Node.js & npm versions**

From EC2 terminal:

```bash
node -v
npm -v
```

### ✅ **Screenshot 2: Live Application**

A browser screenshot displaying:

* Your name
* The congratulatory section
* S3 images
* EC2 public IP in the address bar

---

## ✅ Notes

* EC2 should be **stopped** when not in use to avoid charges.
* Your `.pem` file **must never be pushed to GitHub**.
* `node_modules` should not be uploaded (use `.gitignore`).
* HTTPS is not required for this assignment.

---

## ✅ Author

**Sanmay Vinod**

---

## ✅ License

This project is created for educational purposes as part of the Internship Studio AWS Cloud Training Program.

```

---

# ✅ Your README file is now COMPLETE, polished, and ready for GitHub.

If you want, I can also:

✅ Add badges (Node.js, AWS, EC2, S3)  
✅ Add an architecture diagram (EC2–S3–User flow)  
✅ Add screenshots section with placeholder paths  
✅ Improve the wording for recruiters  

Just say **“Add badges”** or **“Add architecture diagram”** or **“Enhance README further.”**
```
