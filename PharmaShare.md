
PharmaShare
===============

## Background
The concept was inspired by the realisation that many people have unused or extra medication. Those people are willing to share the medicines with the people who are in need i.e. for the people looking for the medicine which are not available in the neighbourhood. The project's goal was to build a platform where individuals could simply and securely exchange medication with those in need, minimising waste and assisting those in need. 


## Solution
A platform is necessary to aid those in need as well as those ready to share the medicine. The PharmaShare web-based application assists in bridging the distance between the two parties. PharmaShare allows people (Suppliers) to upload excess medicine into the app, and those (Consumers) in need may search for medicine and request them by giving the requisite prescription. Supplier can accept or reject an order based on the information given. If the supplier allows it, the consumer can view the Supplier's information and contact him. If the Supplier rejects it, the Consumer will be unable to view the Supplier's data. Irrespective of the approval or rejection, once the status is provided, Consumer will not be able to see the medicine in his search list. Consumer will not be able to see the drug in his search list once the status has been supplied, regardless of whether it has been approved or rejected. 

## Architecture
- ![Architecture Diagram](https://github.com/sngrmvj/PharmaShare/blob/main/assets/Architecture-diagram.png)
- ![Cloud Architecture Diagram](https://github.com/sngrmvj/PharmaShare/blob/main/assets/Cloud-Architecture.png)

## Application components
- Application has backend, frontend and database.
- **Backend**
   * Backend is developed using Python (Flask) where APIs and database models are defined.
   * Authentication is also handled in the same framework.
   * It has the REST API architecture that helps us to query the details of the requests, responses and data stored.
   * Here, we are using FHIR MedicationRequest object to store the prescription details provided by the consumer.
- **Frontend**
   * Frontend is developed using ReactJs.
   * Both Supplier and Consumer has different login and registration checks even though the pages are single.
   * Supplier
      * The supplier might complete a form to publicise the specifics of the excess medicament. In the supplier view, the published medicine details are displayed in a table. The supplier also has a table that indicates the specifics of the Consumer's request for the drug. Supplier may access the request's information as well as the prescription, which he can accept, deny, or return back.
   * Consumer
      * Consumers search for extra drugs based on their area. The location is retrieved from the database based on the locations filled out by every supplier. When Consumer choose the place, a table containing all of the medicine appears for that location. The consumer can check the medicine's information and submit a request by submitting the prescription. There is a table below, consumers may see all of the requests that have been made.
- **Database**
   * We used postgresql in docker for the database.
- **Deployment**
        * Web application is deployed into `Azure` 
        * `Azure` services 
            * Container Apps
            * Azure Container Registry
            * PostgreSQL service.
- *How to run the application*
  * Database 
     * It can be started by running the `docker compose up` using the docker-compose.yml
  * Frontend
     * We need to install node_modules which can be done using `npm install`. Once it is done we can start the application `npm start`.
  * Backend
     * We need to install the requirements `pip3 install -r requirements.txt`. Once it is done run `python3 run.py` which will create all the tables. 
     * Note - If it did not create the tables, please check the postgres URL in `setup.py`


## Furture work
- The consumer posts the request for the drug, and suppliers will look for or search for the medicine to share, and if a match occurs, the consumer will be contacted.
- If the supplier is unable to supply the requisite number of medicine but is ready to provide a minimum number.
- Accepting prescription as an image rather than a filled-out form.

