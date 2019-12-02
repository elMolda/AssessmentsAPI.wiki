# Testing Instructions

For installation and set up go to the [read me](https://github.com/elMolda/AssessmentsAPI/blob/master/README.md) file of the repository.

### API Endpoints
* `/ping` -> This endpoint is just for testing server running status. Does not provide any functionality. Only accepts GET requests as follows:
      `GET http://localhost:5000/ping`
* `/test` -> This endpoint handles the creation of assessments. Only receives POST requests with the following structure:
![Example request to test endpoint.](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/postTest.png)

Where `names` are the names of the user. `lastnames` are the last names of the user and `email` is the email of the user.

If the operation is successfully completed returns the following JSON response, with the assigned assessment-key which should be used in following requests.
PHOTO OF RESPONSE
If the operation cannot be completed due to nor providing an valid email returns an error message.


* `/test/<string:assessment_key>/questions/<int:question_n>` -> This endpoint handles the question retrieval and answering. Accepts GET and POST requests.
To do get a specific question corresponding to an assessment then a GET request must be submitted as follows

  `GET http://localhost:5000/test/ASSESSMENT-KEY/questions/QUESTION-NUMBER`

Where `ASSESSMENT-KEY` is the assessment_key returned by the API when sending a valid POST request to `/test`     endpoint, and `QUESTION-NUMBER` is the number of the question in that assessment. For the sake of practice each  assessment has 6 questions, so only numbers form 1 to 6 are allowed.

If the operation is successfully completed returns the following JSON response, with the question data.

PHOTO OF RESPONSE

To answer a question corresponding to an assessment then a POST request must be submitted. The request body changes if the question is or not an open one. This should be handled in front-end logic using this endpoint with GET request first.

If the question is closed request should be sended as follows

![Example of request to answer closed question](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/ansClo.png)

`selectedAnswer` should be one `answerId` from the answers list provided by the GET request to this endpoint.

If the question is OPEN request should be sended as follows

![Example request to answer an open question](https://github.com/elMolda/AssessmentsAPI/blob/master/Modeling/ansOpn.png)

Parameters in the URL remain the same as with GET request example for both closed and open question answering.

When making a POST request to this endpoint there are 3 possibles responses from the server
1. Answer received: Which indicates the answer was successfully submitted and stored in the database.
2. Assessment Finished: In the case the question answered was the last question of the test. The response body is the following. Currently the API does not validate the status of completion of the assessment.
3. Out of time: Which indicate the answer was submitted after the time limit of an hour since the assessment started.


* `/test/<string:assessment_key>/questions` -> This endpoint is for listing all the questions of an assessment. The aim of this endpoint is check that an assessment was successfully created after sending a POST request to /test endpoint.
   This endpoint accepts only GET requests and should be send as follows:
   `GET http://localhost:5000/test/ASSESSMENT-KEY/questions`
   
    If successfully the response body is as follows:
RESPONSE BODY


