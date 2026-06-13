```markdown
# AI Resume Analyzer & Candidate Evaluation System - Backend

## Project Title
AI Resume Analyzer & Candidate Evaluation System

## Team Information
**Team Name:** CSE4204-8C-T04  
**Section:** 8C  
**Team Leader:** Shaik Taz Uddin (ID: 11220320925)  
**Members:**  
- MD Sakib Al Hasan (ID: 11220320926)  
- Jarin Tasnim (ID: 11220320930)  
- Md. Junaidul Haque (ID: 11220320932)  

**Backend Repository:** [GitHub Link](https://github.com/shaikTazUddin01/AI-Resume-Analyzer_Backend.git)  

## Objectives
- Build a secure backend for Admin/HR and AI integration  
- Store job, candidate, and resume data efficiently  
- Run AI-powered resume analysis with Gemini API  
- Generate candidate scores, rankings, and shortlist  
- Provide analytics data for frontend dashboard  


## Features
- Admin/HR registration and login  
- JWT-based secure authentication  
- Job creation and management endpoints  
- Resume storage and retrieval  
- AI-based resume analysis using Gemini API  
- Generate scores, ranking, and shortlist  
- Analytics API for dashboard  

## Technology Stack
- Backend: **Node.js + Express.js**  
- Database: **MongoDB**  
- Authentication: **JWT**  
- AI Integration: **Gemini API**  

## Repository Structure
```plaintext
backend/
├── controllers/        # API controllers
├── models/             # Mongoose models: Admin, Job, Candidate, Resume, Analysis
├── routes/             # API endpoints
├── services/           # Gemini AI integration, scoring logic
├── middlewares/        # JWT auth & error handling
├── config/             # Database & environment configuration
├── server.js           # Entry point
└── package.json
