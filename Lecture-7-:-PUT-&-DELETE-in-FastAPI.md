Till now we have cover create and retrive endpoint, Now we will see, Update and Delete Method(PUT, DELETE). and end the project here.
<img width="1373" height="644" alt="image" src="https://github.com/user-attachments/assets/5d53fb4f-53c8-436d-870c-52243874fd6a" />

## Update Endpoint : 
Now for update request we will create new endpoint with name '/edit'. Which will receive one or more parameter need to change with pateint id whose parameter need to change. For this we need to prepare new pydantic model because previous pydantic model require all the parameter as mandatory field thus we will create new pydantic model where our field will be optional. First we will receive patient id as PATH parameter, and provide data in JSON format.

<img width="766" height="443" alt="image" src="https://github.com/user-attachments/assets/20ca2026-19f3-48f4-adcc-160db2f1b0c3" />
 
Lets do all this coding with our project ;
PUT request :
1. We need to create new Pydanytic model because in "Patient" model , every field is available . We need to create other model which will receive different set of parameter.

2. Load the data

3. Check requested patient is available in JSON, if not raise Exception

4. If available, add field in JSON.

5. In order to calculate BMI and Verdict, pass That patient data form Patient Pydatic model

Code : 

`from fastapi import FastAPI, Path, HTTPException,Query
from pydantic import BaseModel,Field
from fastapi.responses import JSONResponse
from typing import Annotated, Literal
import json
import os
app = FastAPI()

from pydantic import BaseModel, Field
from typing import Annotated, Literal, Optional

class Patient(BaseModel):
    patient_id: Annotated[str, Field(..., description='Unique id for each patient', examples=['P001'])]
    name: Annotated[str, Field(..., description='Name of patient', examples=['Ajay Mehta', 'Vijay P'])]
    city: Annotated[str, Field(..., description='Name of City', examples=['Pune'])]
    age: Annotated[int, Field(..., description='Age of Patient', examples=[21])]
    gender: Annotated[Literal['male', 'female', 'transgender'], Field(..., description='Gender of Patient', examples=['male'])]
    height: Annotated[float, Field(..., description='Height of Patient (in meters)', examples=[1.75])]
    weight: Annotated[float, Field(..., description='Weight of Patient (in kg)', examples=[70])]
    
    @property
    def bmi(self) -> float:
        """Calculates BMI based on height and weight."""
        return round(self.weight / (self.height ** 2), 2)

    @property
    def verdict(self) -> str:
        """Returns verdict based on BMI value."""
        bmi = self.bmi
        if bmi < 18.5:
            return 'underweight'
        elif bmi < 25:
            return 'normal'
        elif bmi < 30:
            return 'overweight'
        else:
            return 'obese'

class Patient_Update(BaseModel):
    patient_id: Annotated[Optional[str], Field(None, description='Unique id for each patient')]
    name: Annotated[Optional[str], Field(None, description='Name of patient')]
    city: Annotated[Optional[str], Field(None, description='City name')]
    age: Annotated[Optional[int], Field(None, description='Age of patient')]
    gender: Annotated[Optional[Literal['male', 'female', 'transgender']], Field(None, description='Gender of patient')]
    height: Annotated[Optional[float], Field(None, description='Height in meters')]
    weight: Annotated[Optional[float], Field(None, description='Weight in kg')]

    @property
    def bmi(self) -> float:
        """Calculates BMI based on height and weight."""
        return round(self.weight / (self.height ** 2), 2)

    @property
    def verdict(self) -> str:
        """Returns verdict based on BMI value."""
        bmi = self.bmi
        if bmi < 18.5:
            return 'underweight'
        elif bmi < 25:
            return 'normal'
        elif bmi < 30:
            return 'overweight'
        else:
            return 'obese'


def load():
    """Load existing patients data from JSON file."""
    if not os.path.exists('patient.json'):
        return {}  # Return empty dict if file doesn't exist

    with open('patient.json', "r") as f:
        try:
            data = json.load(f)
            if not isinstance(data, dict):
                return {}
            return data
        except json.JSONDecodeError:
            # File is empty or invalid JSON
            return {}


def save(data):
    """Save patients data to JSON file."""
    with open('patient.json', "w") as f:
        json.dump(data, f, indent=4)
    
@app.get("/")
def intro():
  return {'message':'Patient managemnet system API'}

@app.get('/about')
def about():
  return 'This is pateint management system'

@app.get('/view')
def view():
  data=load()
  return data

@app.get('/patient/{patient_id}')
def view_patient(patient_id : str = Path(...,description = 'ID of the patient in the DB', example = 'P001')):
  data=load()
  if patient_id in data:
    return data[patient_id]
  raise HTTPException(status_code = 404, detail = 'Patient not fount')

@app.get('/sort')
def sort(
    sort_by: str = Query(..., description='Order the patient by weight, height or bmi'),
    order: str = Query(..., description='Sort in ascending or descending order')
):
    valid_fields = ['height', 'weight', 'bmi']

    if sort_by.lower() not in valid_fields:
        raise HTTPException(status_code=404, detail=f'Please select valid field from {valid_fields}')

    if order.lower() not in ['asc', 'desc']:
        raise HTTPException(status_code=404, detail='Please select valid order: asc or desc')

    data = load()

    sorted_data = sorted(
        data,
        key=lambda x: x.get(sort_by.lower(), 0),
        reverse=False if order.lower() == 'asc' else True
    )

    return sorted_data
  
  
@app.post('/create')
def create_patient(patient:Patient):
  
  data = load()
  
  if patient.patient_id in data:
    return HTTPException(status_code = 400, detail = 'Patient with given ID already presnt in DB')
  
  data[patient.patient_id] = patient.model_dump(exclude={'patient_id'})
  
  save(data)
  return JSONResponse(
    status_code=200,
    content={"message": "New Patient created"}
 )
    
    

@app.put('/edit/{patient_id}')
def update_patient(patient_id : str,update_data : Patient_Update):
  
  data = load()
  
  if patient_id not in data:
    raise HTTPException(status_code = 404,
                        detail = 'Patient not found')
  
  updated_data = update_data.model_dump(exclude_unset = True)
  
  for key , value in updated_data.items():
    data[patient_id][key] = value
    
  data_dict = data[patient_id]  
  
  data_new = Patient_Update(**data_dict)
  
  data[patient_id] = data_new.model_dump(exclude={"patient_id"})
  
  
    
  save(data)
  
  
  
  return JSONResponse(status_code = 200,
                      content = {
                        "msg" : 'updation done'
                      })   
    
    
@app.delete('/delete/{patient_id}')
def delete_patient(patient_id):
  data = load()
  
  if patient_id not in data:
    raise HTTPException(status_code = 404,
                        detail = 'Patient is not available')
   
  data.pop(patient_id, None)
  
  save(data)
  return JSONResponse(status_code=200,
                      content = {'msg' : 'Pateint removed'})  
    `


