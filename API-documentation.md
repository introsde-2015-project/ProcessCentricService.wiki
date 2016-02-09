#Storage Service API documentation

**API endpoint: <https://processcentric-introsde.herokuapp.com/>**

**Content-type: application/json**

##Persons
    
**POST /persons**  
Create new person

* Parameters:
 * Person person
* Sample input

		{
		    "firstname": "Dummy",
		    "lastname": "Test",
		    "birthdate": "1965-02-12"
		}

* Sample output

		{
		  "idPerson": 104,
		  "firstname": "Dummy",
		  "lastname": "Test",
		  "birthdate": "1965-02-12",
		  "healthProfile": null,
		  "goals": null,
		  "imageUrl": null
		}

**PUT /persons/{personId}**  
Update person

* Parameters:
 * Person person
 * int personId
* Sample input

		{
		    "firstname": "Test"
		}

* Sample output

		{
		  "idPerson": 1,
		  "firstname": "Test",
		  "lastname": "Luke",
		  "birthdate": "1965-02-12",
		  "healthProfile": null,
		  "goals": null,
		  "imageUrl": "http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png"
		}

## Measures


**POST /persons/{personId}/{measureType}**  
Create new measure

* Parameters:
 * Measure measure
 * int personId
 * String measureType
* Sample input

		{
		  "value": 87
		}

* Sample output 

		{
		  "mid": 886,
		  "date": "2016-02-09",
		  "measureName": "weight",
		  "value": 87
		}


## Goals 

**POST /persons/{personId}/goals**  
Create new goal for person

* Parameters:
 * Goal goal
 * int personId
* Sample input

		{
		  "goalName": "Daily steps count:",
		  "value": 10000
		}

* Sample output

		{
		  "gid": 160,
		  "measureName": "steps",
		  "goalName": "Daily steps count:",
		  "value": 10000,
		  "date": "2016-02-09"
		}

**PUT /persons/{personId}/goals/{goalId}**  
Update person goal

* Parameters:
 * int personId
 * int goalId
* Sample input

		{
		  "value": 9000
		}

* Sample output 

		{
		  "gid": 2,
		  "measureName": "steps",
		  "goalName": "Daily steps count:",
		  "value": 9000,
		  "date": "2016-01-01"
		}

## Timelines

**POST /persons/{personId}/timelines**  
Create new timeline for person

* Parameters:
 * Timeline tl
 * int personId
* Sample input

		{
		  "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}"
		}

* Sample output

		{
		  "date": "2016-02-09",
		  "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}",
		  "timelineId": 437
		} 



