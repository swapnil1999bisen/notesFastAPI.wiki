Path Parameter : 
It is the dynamic part of URM through which we can access particular recourse inside that API

For example we want to GET the information about particular patient. If we see in instagram we want to see someone profile, we want to delete particular post etc such detail can be operated using path param
<img width="1460" height="698" alt="image" src="https://github.com/user-attachments/assets/5560cd64-dd4d-4e33-90e6-c3d16418c95f" />

### Path Function:
Path function is used to provide metadata about path variable, can apply validation, description and other rules.

In order to use this we need to import **Path **class from FastAPI

<img width="931" height="594" alt="image" src="https://github.com/user-attachments/assets/dbb87ab3-3ea6-480d-ae4e-5d3096d64cf9" />
### Code Example :
<img width="1160" height="737" alt="image" src="https://github.com/user-attachments/assets/edeb6382-f304-46d9-a8c3-b23a7a814369" />

### Result in browser: 
<img width="1829" height="846" alt="image" src="https://github.com/user-attachments/assets/fc2d19fa-c69d-4ea6-9970-20350483d087" />


## HTTP Status Code:

This code are three digit code which indicated status of request. 
<img width="982" height="828" alt="image" src="https://github.com/user-attachments/assets/8232af17-3d3e-4ecd-b4ef-bac86fd648af" />

some famous status code :
<img width="1110" height="761" alt="image" src="https://github.com/user-attachments/assets/276123fb-d49e-4123-9fcb-0e32398e21cb" />

In code instead of giving simple error we can rause HTTPException , in order to use it , we need to use **HTTPException **Class from FastAPI.

### Code Example:
<img width="1182" height="774" alt="image" src="https://github.com/user-attachments/assets/8ca51bcb-5e1c-4a4a-9707-07c930513b30" />

### Result:
Tried with invalid patient ID:
<img width="1755" height="541" alt="image" src="https://github.com/user-attachments/assets/6acacb90-13fb-495d-b494-a0ee42acd707" />


