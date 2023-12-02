# User Manual
## Introduction
### Welcome to AI Generating application known as "AI Learning Platform", a revolutionary tool design to assist educators and trainers in creating tailored, engaging and informative courses using the power of Artificial intelligence. this manual will guide you through every step of process to ensure a smooth and productive experience.
## System Requirements:
Before Beginning, ensure your device meets the following requirements:
* Operating System: Windows 10 or higher, MacOS X 10.14 or higher
* Processor: Intel Core i5 or better
* RAM: Minimum 8GB
* Hard Drive Space: 500MB free space
* Internet Connections: Broadband(min. 10 Mbps download speed)
 
## Starting the Application
* Open the application from your desktop or application folder.

<img width="405" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/ee99b78d-319b-4116-b827-bce235c66b51">
<br></br>
<br></br>

* #### Enter your login credentials.


<img width="395" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/02844cc9-8dc5-46b9-a9db-c5b35d328c76">

Google authorization for users
<br></br>
<br></br>


* Familiarize yourself with the dashboard, where you can access all major features: Course Creation, My Courses, Settings and Help.


<img width="437" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/a745195a-f7d4-45e7-9792-c9349dec9b5e">

<br></br>
<br></br>

#### Course Topic Selection
* Click on ‘Create New Course’.
* Enter a course title and a brief description.
* Select a subject area from the dropdown list.
* Define the target audience for your course. 


<img width="405" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/44fd0390-39f5-4201-a2d3-b681d77d472c">

<br></br>
<br></br>

#### Content Generation
* click ‘Generate Content’.
* Input key topics or concepts for the lesson.
* Adjust the AI settings (tone, depth, length).
* Click ‘Generate’ and wait for the AI to produce content.
* Review the generated content and make manual adjustments as needed.


<img width="417" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/aaf5c60a-5b46-4c3a-825b-f9c332826702">
<br></br>
<br></br>


#### After that videos, summary and quizzes are generated automatically using open AI.


<img width="411" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/f9ae5bb3-461b-4698-81fd-82146bfc5a07">

<br></br>

<img width="417" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/4fb42bd5-df48-4e9d-a4fd-e25117768b32">


#### This is how the content page will look. (still in development)
<br></br>


### Additional Features:

#### Gallery Page:


<img width="357" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/8c149c70-6d86-4a37-a8b6-9d1fea00722d">

<br></br>


#### Settings Page:

<img width="401" alt="image" src="https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3/assets/74588709/45aa6e4a-debd-412c-9061-e0db13ebdab5">

<br></br>

### Technical Support

* For technical support, access the 'Help' section in the application or visit [support website link].

## Installation

## AI Learning Platform

AI Learning Platform is a Next.js application designed to provide an interactive and comprehensive environment for learning and exploring various aspects of Artificial Intelligence. It integrates a multitude of APIs including PlanetScale DB, Stripe, YouTube, Unsplash, OpenAI, and Google OAuth to offer a diverse and enriched user experience.

## PREREQUISITES

Before you begin, ensure you have met the following requirements:

Node.js and npm installed (see Node.js for installation instructions).

An account and API keys for:

PlanetScale DB
Stripe
YouTube Data API
Unsplash API
OpenAI API
Google OAuth Client

## INSTALLATION

1.Clone the repository:

git clone https://github.com/AnirudhVijayaraghavan/CSYE7230-Software-Engineering-Project_A3.git

cd CSYE7230-Software-Engineering-Project_A3

2. Install dependencies:

npm install


## CONFIGURATION

Create a .env.local file in the root directory of your project and add the following environment variables:

env

PLANETSCALE_DB_URL=your_planetscale_db_url

STRIPE_API_KEY=your_stripe_api_key

YOUTUBE_API_KEY=your_youtube_api_key

UNSPLASH_API_KEY=your_unsplash_api_key

OPENAI_API_KEY=your_openai_api_key

GOOGLE_CLIENT_ID=your_google_client_id

GOOGLE_CLIENT_SECRET=your_google_client_secret

Replace your_* with your actual API keys and credentials.

## Running the Application

To run the application in development mode:

npm run dev

Your app should be available at http://localhost:3000.

## Building for Production

## To create a production build:


npm run build

## To start the production server:


npm start


## Linting

To lint the code:


npm run lint


## Contributing


Contributions are welcome! For major changes, please open an issue first to discuss what you would like to change.










