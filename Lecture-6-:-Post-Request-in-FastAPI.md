Lets recap whatver we have learnt till now :
<img width="1504" height="863" alt="image" src="https://github.com/user-attachments/assets/31b29ec0-3a16-41c2-9387-80e2df0cdad3" />

We are creating Patient management System, where our Home and about were the toys endpoint and implement Retrieve operation with the help of "PatiendID" and "sort" where we learn concept of Path parameter (the dynamic part of endpoint for retrieving particular recourse ), path function a, query parameter (for retrieving data in some logical order) and Query function.

HTTP request Body:

HTTP request body us portion of HTTP reuest sent by client which contains the information which is sent to server using PUT and POST  for updating and creating the resource. Server extract the required information from request body and create and update the resourse.

<img width="554" height="236" alt="image" src="https://github.com/user-attachments/assets/a88479b7-9028-465a-99aa-5ff1028f987f" />


As per below image, client the HTTP requet to server , server receive it and validate using pydatic , if validation fails, error is raised else new record add 
<img width="1234" height="681" alt="image" src="https://github.com/user-attachments/assets/4b0af411-180a-4600-926d-5a1bcd025814" />

Lets implement post method with code :

`from fastapi import FastAPI, Path, HTTPException,Query`
`from pydantic import BaseModel,Field`
`from fastapi.responses import JSONResponse`
`from typing import Annotated, Literal`
`import json`
`import os`
`app = FastAPI()`

`from pydantic import BaseModel, Field`
`from typing import Annotated, Literal`

`class Patient(BaseModel):`
    `patient_id: Annotated[str, Field(..., description='Unique id for each patient', examples=['P001'])]`
    `name: Annotated[str, Field(..., description='Name of patient', examples=['Ajay Mehta', 'Vijay P'])]`
    `city: Annotated[str, Field(..., description='Name of City', examples=['Pune'])]`
    `age: Annotated[int, Field(..., description='Age of Patient', examples=[21])]`
    `gender: Annotated[Literal['male', 'female', 'transgender'], Field(..., description='Gender of Patient', examples=['male'])]`
    `height: Annotated[float, Field(..., description='Height of Patient (in meters)', examples=[1.75])]`
    `weight: Annotated[float, Field(..., description='Weight of Patient (in kg)', examples=[70])]`
    
    `@property`
    `def bmi(self) -> float:`
        `"""Calculates BMI based on height and weight."""`
        `return round(self.weight / (self.height ** 2), 2)`

    `@property`
    `def verdict(self) -> str:`
        `"""Returns verdict based on BMI value."""`
        `bmi = self.bmi`
        `if bmi < 18.5:`
            `return 'underweight'`
        `elif bmi < 25:`
            `return 'normal'`
        `elif bmi < 30:`
            `return 'overweight'`
        `else:`
            `return 'obese'`



`def load():`
    `"""Load existing patients data from JSON file."""`
    `if not os.path.exists('patient.json'):`
        `return {}  # Return empty dict if file doesn't exist`

    `with open('patient.json', "r") as f:`
        `try:`
            `data = json.load(f)`
            `if not isinstance(data, dict):`
                `return {}`
            `return data`
        `except json.JSONDecodeError:`
            `# File is empty or invalid JSON`
            `return {}`


`def save(data):`
    `"""Save patients data to JSON file."""`
    `with open('patient.json', "w") as f:`
        `json.dump(data, f, indent=4)`
    
`@app.get("/")`
`def intro():`
  `return {'message':'Patient managemnet system API'}`

`@app.get('/about')`
`def about():`
  `return 'This is pateint management system'`
````
`@app.get('/view')`
`def view():`
  `data=load()`
  `return data`

`@app.get('/patient/{patient_id}')`
`def view_patient(patient_id : str = Path(...,description = 'ID of the patient in the DB', example = 'P001')):`
  `data=load()`
  `if patient_id in data:`
    `return data[patient_id]`
  `raise HTTPException(status_code = 404, detail = 'Patient not fount')`

`@app.get('/sort')`
`def sort(`
    `sort_by: str = Query(..., description='Order the patient by weight, height or bmi'),`
    `order: str = Query(..., description='Sort in ascending or descending order')`
`):`
    `valid_fields = ['height', 'weight', 'bmi']`

    `if sort_by.lower() not in valid_fields:`
        `raise HTTPException(status_code=404, detail=f'Please select valid field from {valid_fields}')`

    `if order.lower() not in ['asc', 'desc']:`
        `raise HTTPException(status_code=404, detail='Please select valid order: asc or desc')`

    `data = load()`

    `sorted_data = sorted(`
        `data,`
        `key=lambda x: x.get(sort_by.lower(), 0),`
        `reverse=False if order.lower() == 'asc' else True`
    `)`

    `return sorted_data`
  
  
`@app.post('/create')`
`def create_patient(patient:Patient):`
  
  `data = load()`
  
  `if patient.patient_id in data:`
    `return HTTPException(status_code = 400, detail = 'Patient with given ID already presnt in DB')`
  
  `data[patient.patient_id] = patient.model_dump(exclude = 'patient_id')`
  
  `save(data)`
  `return JSONResponse(`
    `status_code=200,`
    `content={"message": "New Patient created"}`
 `)`


Here We learn how to send POST HTTP request to server, what we are doing is
    
