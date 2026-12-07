# Student E-Portfolio

A responsive, static student portfolio that can be deployed directly to Vercel.

## Deploy to Vercel
1. Extract this ZIP file.
2. Upload the project folder to a new GitHub repository.
3. In Vercel, choose **Add New → Project**, import the repository, and deploy.
4. No build command or environment variables are required. The project is plain HTML, CSS, and JavaScript.

## Features
- Student name, grade and section, school year, school, and class adviser
- Editable subject scores and remarks
- Multi-photo activity gallery with captions
- Learning reflection
- Print / Save as PDF

## Important note about photo uploads and saving
This is a static, no-backend version. Profile details, scores, and reflection are saved in the visitor's browser using local storage. Uploaded photos are displayed in the current page session and are not uploaded to a server. They will not automatically appear on another device or for another visitor. For permanent, shared photo uploads, connect a storage service and database (for example, Supabase or Firebase) and add authentication/security rules.

The sample profile and scores are placeholders. Replace them with the student's actual information.
