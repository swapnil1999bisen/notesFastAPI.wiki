# Introduction to FAST API:

Fast API is modern , high performance framework for building API with python. Industry grade API can be created using FAST API.
FAST API build using two python libraries : 1) Strallete 2)Pydantic

When we send HTTPS request to API and when HTTPS request send response to API all this done via starlatte. In short it will manage how API receive request and send back response. 

Another model is Pydantic. It will use for Data validation and Type hinting. Python automatically not provide type validation and hinting. All this thing can be done by Pydantic Model. 
<img width="1132" height="638" alt="image" src="https://github.com/user-attachments/assets/86eb11c3-3ab2-4ecc-8b50-7bb34f3f059d" />

# Philosophy of fast API:

<img width="1149" height="614" alt="image" src="https://github.com/user-attachments/assets/fb01c9e9-627e-44d2-bb57-8d98e753ee31" />

## Fast to run:The  performance of fast API is very good. In older API , they take long time to serve the request and that is why application take longer to serve the user request
## Fast to code : In order to use older API , we had to prepare lot of boiler plate code, but this is not it, in the case of FAST API, there is very less code require to use fast API


### Why Fast API run the fast:

<img width="1868" height="787" alt="image" src="https://github.com/user-attachments/assets/ea479379-4608-4b65-8668-7435918819b6" />

Now lets discuss , FAST API works behind the scenes as above image describes we have ML model which takes two feature value from end point and generate the prediction. For that our API should be deployed on the AWS . Deployed as an API business logic should be their on AWS. When client make request in the form of HTTP request , it will hit endpoints. On AWS web server is there which will actively listen client request using machine port. When request come in the form of HTTP request. It will send to **SGI(Server Gateway interface)** . As HTTP request contain other information other than feature value like type of request , endpoints, host , content type, content length. Python does not understand HTTP request directly so SGI convert HTTP request into python understandable format and give to python, python process it and send back to SGI, again SGI convert back into HTTP request and give back to web server. which will send it to client.

First discuss why old API like Flask were slow:
 
If you see in below picture, Flask uses WSGR which means werkzeug library . There are two type of **SGI** and WSGI used by Flask and ASGI uses by Fast API. As Flask uses WSGI which again uses werkzeug library , which is synchronous and blocking in nature which means If you are making 5 request , It will serve one request at a time which creates scalability and blocking issue. Wen server used by Flask in Gunicorn which is again Synchronous.

Coming to Fast API, Fast API uses **ASGI** implemented using Starlette which is Asynchronous in nature which means it handle concurrent requests , again API code use multithreading concept and it used **Uvicorn ** web server who support Asynchronous client request .

<img width="1498" height="782" alt="image" src="https://github.com/user-attachments/assets/bd72dc56-cd55-43c6-89a8-c2b083c868d8" />


### Why FastAPI fast to code:

<img width="557" height="347" alt="image" src="https://github.com/user-attachments/assets/e8a60505-e9e4-4122-9147-0d70af969bb9" />

**Automatic Input Validation:**
While writing industry standard code , we want multiple restriction on data , as python support dynamic type which means same variable can accept multiple type of value , to stop this Fast APC comes with tied support of pydantc model, by sung this we can achieve this validation in very short code.

**Automatic Generated Interactive Documentation **: Writing code and creating documentation to make clear the purpose of code to client is different things. As we go with creating API , Fast API create automatic documentation. Like purpose of endponint, value accepted by endpoint , value returned by endpoints.

**Strong support to ML/DL libraries**

Installation and Code Demo 👍:

1. Install VENV
Create -- python -m venv myenv
Active -- myenv/Scripts/Activate

2. Install FastAPI  -- Automaticlly install starllate, pydatntic,other supporting libs

3. create object of Fast API class, create route using @app decorater , 

<img width="1445" height="912" alt="image" src="https://github.com/user-attachments/assets/ada08ee7-b1f5-4846-926e-bb68c383aced" />





 



