AWS Project 1 – EC2 and S3 Deployment

This project demonstrates how to deploy a Node.js application on an AWS EC2 instance and how to load images from an Amazon S3 bucket. It was created as part of the Internship Studio AWS Training Program.

------------------------------------------------------------
PROJECT OVERVIEW
------------------------------------------------------------
The application displays:
- A congratulatory message
- A styled HTML page
- A career guidance section
- Three images hosted publicly on S3

The Node.js server runs on an EC2 instance on port 80.

------------------------------------------------------------
TECHNOLOGIES USED
------------------------------------------------------------
- AWS EC2
- AWS S3
- Node.js
- Express.js
- HTML and CSS

------------------------------------------------------------
FOLDER STRUCTURE
------------------------------------------------------------
app.js
completion.html
package.json
package-lock.json
.gitignore
README.md

------------------------------------------------------------
RUNNING LOCALLY
------------------------------------------------------------
1. Install dependencies using:
npm install

2. Start the application using:
node app.js

3. Open this URL in your browser:
http://localhost:80/

------------------------------------------------------------
DEPLOYMENT INSTRUCTIONS (SUMMARY)
------------------------------------------------------------
1. Launch an EC2 instance (Ubuntu)
2. SSH into the instance
3. Install Node.js and npm
4. Upload the project using SCP
5. Unzip the file and install dependencies
6. Start the server using:
sudo node app.js

Access the app through:
http://your-ec2-public-ip/

------------------------------------------------------------
S3 SETUP (SUMMARY)
------------------------------------------------------------
1. Create an S3 bucket
2. Disable block public access
3. Upload image files
4. Copy public object URLs
5. Replace image links inside completion.html

------------------------------------------------------------
REQUIRED SCREENSHOTS
------------------------------------------------------------
1. Node.js and npm versions shown on EC2 terminal
2. The live web page running from the EC2 public IP

------------------------------------------------------------
IMPORTANT NOTES
------------------------------------------------------------
- Stop the EC2 instance when not in use to avoid charges
- Do not upload the .pem file to GitHub
- Do not upload node_modules
- HTTPS is not required for this project

------------------------------------------------------------
AUTHOR
------------------------------------------------------------
Sanmay Vinod
