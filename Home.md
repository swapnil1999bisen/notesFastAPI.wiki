# notesFastAPI

##FAST API Introduction: 
- Fast API is very famous now a day, Almost every ML company use it.
- What is API: 
   -- API is mechanism that allow two or more software component to communicate with each other by following certain set of rule.
   -- For example if your are one "Udemy" website and searching for some course, when you enter course name in search bar , that name go to API and API         request to backend and in backend all the course related to course name have been searched, response API is generated sent back to front end.
   -- Here, API allows communicate between front and backend
              
    
<img width="1069" height="549" alt="image" src="https://github.com/user-attachments/assets/bb96b9f0-2fc5-4627-812c-9556e2c6e5cc" />

## Analogy for API :

Lets suppose you have went to hotel for dinner , here you want to make request for food to be serve. So you will make request to Waiter , Waiter convey that request to Chef , Chef will prepare food and handover back to waiter. Waiter will place that food on plate in certain order and offer to you. 

In above scenario, you are act line front end who request for some data, Waiter is API who send that request to backend , backed process your request and give back to API and you have it.

<img width="1118" height="652" alt="image" src="https://github.com/user-attachments/assets/74f5124c-162e-4895-a4a1-25899484d924" />

## Need for API:

Lets understand need of API with the help of IRCTC like application. Lets suppose you want to book train between two station on particular date, you have to enter source and destination station name with date. What happen in earlier when API was not there, all the information is sored in DB and backend has one function which take station name and date and fetch the available train for selected date. As there were no API , Front end communicate to backend with HTTP request, as all the code for backend , front end and DB is used to available under single application. This kind of architecture is known as Monolithic architecture. In such architecture when you make change in one component , is will effect all other related component.

Another major drawback is , as all the component are tightly coupled, the third party want to access the database via backend it can't as all the component and under one umbrella.

For example , the companies like MakeMyTrip, ixigo etc want to IRCTC station data, they can't directly access database as they might alter the data, but by one mean they can do this by requesting the backend, again backend is tightly coupled which not allow third party to communicate.

So solution to this is de-coupled component, developed each software as independent software. And they can intact which other by API. If software like MakeMyTrip, yatra want IRCTC DB information they can hit API endpoint. API data is publicly available. endpoint are special function which fetch the requested information. We can apply constraint to stop malicious information into database.

<img width="1154" height="645" alt="image" src="https://github.com/user-attachments/assets/9d9c2e00-35c7-461c-99d8-77b3d89ae2f8" />

Here, our front end not treated as specially , it is get treated as other applications like yatra, MakeMyTrip getting treated.
As we discussed in definition of API it have to follow some protocol, it basically follows HTTP protocol. As other software which are requesting information to DB might developed in different programming language, they need format of API information that they all can understand . So, JSON is the universal format which all application understand. 

<img width="1162" height="644" alt="image" src="https://github.com/user-attachments/assets/2f336ee4-cb6a-4b5f-bed4-5e2422462975" />

Went back in day , during 2010 to 2012 , large amount of population get switched from keypad mobile to android , iphone . In order to make business , only website will not work, there should have application in all the platform like android and iphone mobile. Creating monolithic application will not solve this problem. as they need different Database , backend for each platform. and making database change will not reflect on another platform. Again to handle 3 different application, three team will required. To overcome this API come in the picture. Database and backend will shared by all the front end of this three platform. If the need information they will connect with the help of API. If one platform male change this will reflect to all

#API with ML/DL Perspective :

<img width="1139" height="631" alt="image" src="https://github.com/user-attachments/assets/3315de4f-01f8-45b8-acbf-e79e376fe57d" />

Now difference between using API in software and in model. When model trained on large data and when it ensure model are predicts correct response, model can put in front of people to use. In order to interact with model we can use website which will request to backend and backend bring the answer from model and provide to user in the front end. When chatGPT launched in the market , it got popularity and many companies wants to use it service. As below picture describes , chatbots want to use service of ChatGPT to enhance user experience , E- commerce business like Amazon want to summarize user revies using model or some RAG system want to use GPT, all these done by API. They all hit API endpoint request to model , model create response in JSON format , sent back to all this peers .

<img width="929" height="650" alt="image" src="https://github.com/user-attachments/assets/229e9711-ea40-4856-aaaf-2015eb2fca0a" />
 








  