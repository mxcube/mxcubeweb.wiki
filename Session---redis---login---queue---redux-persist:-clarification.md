# Session + redis + login + queue + redux-persist: clarification

Disclaimer: this page explains the idea behind the session on the server, what the original intent was, and what was implemented at some point ; now we probably need to make some updates, as our initial thoughts have probably evolved with the project. Current code in MXCuBE 3 might even be broken. You've been warned !

## Session

Session is the time interval when a client logs into a server and logs out of it ; basically it covers the concept of *identifying a user*, *keeping track of connections* ('who' called a route ?), and *storing data* which is needed to be held across this session.

We decided to do *server-side sessions*, which means session data is stored on the server, not on the browser. The session is identified on both client and server thanks a to *session identifier*, which is stored in a cookie on the client. The cookie is sent on every HTTP request, this is how the link is made between client and its corresponding session on the server. This has many advantages:
- full control of session stays on the server - we can terminate a session on demand instantly
- storage space is 'unlimited' (well, it is limited by free space available on the server, but not because of the technique)
- implementation and user details are not exposed since only reference to session data is stored in the cookie
- implementation of session management can change easily since we store the session state ourselves and is not “in the wild” (i.e. not stored on many different browsers).

For Flask, a Session object is a dictionary-like object containing key-value pairs of session variables and associated values.
Once the session is established, we can refer to the Session object in each route that gets called.

## Redis

Flask supports sessions thanks to its Session framework. We are using [Flask-Session](https://pythonhosted.org/Flask-Session/) to have a more convenient API on top of Flask `Session` interface. Flask-Session allows to save session data in a variety of formats, in our case we rely on [Redis](http://redis.io), a key-value store, to deal with session storage.

Redis is fast and efficient, and moreover we are already using it at ESRF for several projects, and we are very happy with it.

## Login

When user logs in into MXCuBE 3, a new session is established. If login is successful we store the following data:

   ```{ 'loginID': loginID, 'password': password, 'loginRes': loginRes }```

`loginRes` is a structure like: 
 
   ```{'status':{ "code": "ok", "msg": msg }, 'Proposal': proposal,
       'session': todays_session,
       "local_contact": self.get_session_local_contact(todays_session['session']['sessionId']),
       "person": prop['Person'],
       "laboratory": prop['Laboratory']}```

When user logs out, session information is destroyed.

*Auto-login feature*: if the user sends a cookie corresponding to a session we already keep, and this user is not logged in yet,
MXCuBE 3 logs in as if it was the user using the stored password and user name. This is why we do not need to log in again when
we refresh the application, for example.

## Queue

We thought it would be good to store the queue each time it gets modified in the user session, in order to be able to recover it if needed. The typical scenario is the disconnected client: when client comes back, if it is the same session it would be
great to get back to the same state with the same queue (see issue #366).

We started with making the Queue serializable, so we could pickle the entire queue within the user session. This raises the question of de-serialization for the client: it has to be updated with appropriate data to reconstruct the UI. This is implemented with the `queue_to_json()` method.

## redux-persist

We use the fact that the entire UI state is stored in the redux store on the client side, as a foundation to implement the
Remote Access feature in MXCuBE 3. Persisting the redux store is done thanks to the [redux-persist](https://github.com/rt2zz/redux-persist) library. In our case, we added some custom code to persist the redux store *on the server*, in order to be able to inform *slave clients* of UI state changes, to keep all clients *visually* in sync. 

The UI state (= redux-persist keys and values) is kept *in memory* at the moment. It is *not attached to the user session* in redis. Two different users cannot be logged in at the same time, though: one has to end his session before another user is
allowed to log in.




 
