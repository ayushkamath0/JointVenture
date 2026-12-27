# JointVenture | Hackathon archive

A team prototype for controlling a robotic arm through participant voting and video feedback. It pairs a React interface with a FastAPI backend.

**Team credit** · Forked from [Ryan Vander Stelt’s xarm_live](https://github.com/ryanvanderstelt/xarm_live). The public history also credits [lin-zhang88](https://github.com/lin-zhang88).

**My contribution** · My [UIandAbout commit](https://github.com/ayushkamath0/JointVenture/commit/63388fb68d53a3691849a451158d604219c7a30e) added participant and About pages, navigation, a webcam component and frontend configuration. This work is on a separate branch. The default branch does not contain that commit. The wider system was a team effort.

The original instructions assume compatible equipment and dependencies. Review hardware safety requirements separately before operating any robot.

## Original team instructions

### Install
```
cd backend
pip install -r requirements.txt

cd frontend
npm install
```
### Start Backend
```
uvicorn app:app --reload
```
### Start Frontend
```
npm run dev
```
