Bran made a connection between frontend and backend

* Bunch of api changes on backend
* Based off Tropemetrie's code


Removed hardcoded stuff.
Made a file Populate --> populates frontend with users that are actually in database

Need to make sure messages are saved in db, and also get websocket stuff working


When making a change, both these files need to be changed.
* dmChatBox.vue
* Home.vue
Most errors come from there. Need to inspect and you will see the errors.

Both these commands are needed in order to run both the backend and frontend.


*** Just need to fix real-time direct messages bug by tonight and we'll be good.

--------------------------------------------------------------------- 

We need to run the backend with uvicorn, then also npm for frontend

Backend:
uvicorn app.backend.api:app --host 0.0.0.0 --port 8000 --reload

Frontend:
npm run dev


