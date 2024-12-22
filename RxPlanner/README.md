# RxPlanner

## Description

RxPlanner helps you stay on top of your health so you can walk into your next doctor’s appointment with confidence. Its core feature—a prescription analyzer—lets you upload a photo of your prescription and automatically schedules notifications for refills and dosage times. This project aims to help the significant percentage of individuals who forget to take their medication or request timely refills, making health management simpler and more intuitive.

### What was your motivation?
- To create a tool that makes being health-conscious feel less like a chore and more like a supportive system.

### What problem does it solve?
- RxPlanner addresses the issue of missed dosages and forgotten refills by providing timely notifications and reminders.

### What did you learn?
- *(Feel free to personalize this! Below is a placeholder.)*  
  - How to integrate prescription photo analysis with scheduling features  
  - Best practices for building a seamless user experience in Flask and React  
  - Effective teamwork and problem-solving during a fast-paced hackathon

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Credits](#credits)
- [License](#license)
- [Common Issues](#common-issues)
- [Additional Info](#additional-info)

## Installation

1. **Server Setup**  
   - Navigate to the server folder:
     ```bash
     cd server
     ```
   - Create an `.env` file with the following variables (customize as needed):
     ```
     ROOT_DIREC=<your-root-directory>
     OPENAI_KEY=<your-openai-key>
     ```
   - Activate your virtual environment and install requirements:
     ```bash
     # Example for a Python virtual environment
     source venv/bin/activate
     pip install -r requirements.txt
     ```
   - Start the Flask server:
     ```bash
     python3 main.py
     ```

2. **Front-End Setup**  
   - Navigate to the RxPlanner front-end folder:
     ```bash
     cd RxPlanner
     ```
   - Install dependencies:
     ```bash
     npm install
     ```
     - If `react-router-dom` is missing, install it:
       ```bash
       npm install react-router-dom
       ```
   - Run the development server:
     ```bash
     npm run dev
     ```

3. **Accessing the Project**  
   - Open your browser and navigate to the local server address (typically printed in your terminal after running `npm run dev`).

## Usage

- After setting up both the Flask backend and the React front-end, the application allows you to:
  1. **Upload a Prescription**: Take a photo of your prescription and upload it so RxPlanner can parse the details (powered by Tesseract or similar OCR libraries).
  2. **Schedule Reminders**: Automatically set notifications for dosage times and refill reminders.
  3. **Stay Organized**: Keep track of your current prescriptions and upcoming refill dates in a centralized dashboard.

*(If you have or create screenshots, this is where you would embed them. For now, you can simply describe the usage flow.)*

## Roadmap

- **Insurance Integration**: Add a feature for users to input their insurance details and find local hospitals, eye doctors, or other specialists who accept their insurance.
- **Additional Health Services**: Expand the app to display nearby health services based on user location and insurance coverage.
- *(Feel free to add more future plans here.)*

## Credits

- **Technologies & Libraries**:
  - [OpenAI](https://openai.com/)
  - [React](https://reactjs.org/)
  - [React Router DOM](https://reactrouter.com/)
  - [Tesseract.js](https://tesseract.projectnaptha.com/) or a Python-based OCR solution
  - [PIL (Pillow)](https://pillow.readthedocs.io/en/stable/)
  - [NumPy](https://numpy.org/)
  - [Flask](https://flask.palletsprojects.com/)
  - [Flask-CORS](https://flask-cors.readthedocs.io/en/latest/)

*(List any collaborators or references to tutorials here, if needed.)*

## License

*(Choose a license that best suits your project. For more details, visit [choosealicense.com](https://choosealicense.com/).)*

This project is currently unlicensed. You can add a license file at any time.

## Common Issues

- **Port Conflicts**: If Flask and Vite are running on ports already in use, edit their configurations to run on alternate ports to avoid collision.

## Additional Info

- **Hackathon Participation**: This project was developed (or is being developed) during **Hackathon Cornell Big Red Hacks 2024**.

---
