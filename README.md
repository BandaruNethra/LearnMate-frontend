# LearnMate AI

Students often switch between course notes, practice exercises, and a separate chat tool when they get stuck. I’m building LearnMate to bring those activities into one study app.

![Enrolling in Python for Beginners, opening the next lesson, and refreshing](docs/course-enrollment.gif)

The clip shows enrollment surviving a refresh in the same browser.

## Follow a learner through the app

1. Open **Courses**, choose **Python for Beginners**, and select **Enroll Now**.
2. Open a lesson and move through the modules. Finishing the last lesson marks the course complete and opens its lab. Enrollment and completion are stored in the current browser.
3. The chat screen sends a signed-in learner’s question to a companion FastAPI service. The service looks up the learner’s interests and passes them with the question to Groq.

## Explore my work

- [Course page](app/courses/%5Bid%5D/page.js) — navigation across lessons and modules, enrollment, and the handoff to the lab.
- [Course storage](hooks/useCourseStorage.js) — per-course enrollment and completion flags.
- [Chat interface](app/chat/page.js) and [API handler](https://github.com/BandaruNethra/LearnMate-backend/blob/main/main.py) — the request and response on each side of the tutor flow.

## Try a course locally

Install Node.js 20.9 or newer and npm. From a terminal run

```bash
git clone https://github.com/BandaruNethra/LearnMate-frontend.git
cd LearnMate-frontend
npm ci
npm run dev
```

Open [Python for Beginners](http://localhost:3000/courses/python-beginners). The course content ships with the frontend. Enroll, refresh the page, and check that the course stays enrolled in the same browser.

## AI and account setup

The [backend repository](https://github.com/BandaruNethra/LearnMate-backend) contains the Python service. Chat uses `NEXT_PUBLIC_API_URL` and defaults to port 8000 on localhost. The backend needs a server-side `GROQ_API_KEY`. The login page currently uses a fixed hosted API URL, so changing the chat URL alone will not connect login to a local backend. Saved chat history is still in progress.
