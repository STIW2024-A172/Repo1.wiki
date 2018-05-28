1	USE CASE: VIEW PRODUCTS(EHS_01)

(<img src="http://yuml.me/diagram/usecase/[user]-(view products)" >)<br />

1.1	 BRIEF DESCRIPTION<br />
This use case is enable user to view products that consists of all safety items in the system.<br />

1.2	 PRE-CONDITIONS<br />
	user must visit the system.<br />
<br />	
1.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on user's demand).<br />
<br />
1.4	 FLOW OF EVENTS<br />
1.4.1	Basic Flow (EHS_02_01)<br />
•	user shall click at ‘view products button’ on Main Menu Screen.<br />
•	The system shall display all the safety equipments.<br />
•	user shall click on any items in order to views its full descriptions such as  name, price, functions and  picture <br />
•	The system shall display all descriptions for selected safety equipment. <br />
•       User shall click at ‘home button’ in order to go back to home Screen.<br />
•       The system shall refresh back to home Screen<br />
 
1.4.2	Alternative Flow<br />		
	  No Alternative Flow.

1.4.3	Exceptional Flow<br />
  	  No Exceptional Flow.	

1.5	 POST-CONDITIONS<br />
	 Not Applicable.

1.6	 RULE(S)<br />
       	Not Applicable.

1.7	 CONSTRAINT(S)<br />
	Not Applicable.	<br />
<br />
<br />
<br />
<br />

2	USE CASE: VIEW CATALOGUE (EHS_02)


(<img src="http://yuml.me/diagram/usecase/[user]-(view catalog)" >)<br />




2.1	 BRIEF DESCRIPTION<br />
This use case is enable user to view catalog that consists of all safety items in the system.<br />

2.2	 PRE-CONDITIONS<br />
	user must visit the system.<br />
<br />	
4.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on user's demand).<br />
<br />
2.4	 FLOW OF EVENTS<br />
2.4.1	Basic Flow (EHS_02_01)<br />
•	user shall click at ‘view catalog button’ on Main Menu Screen.<br />
•	The system shall display all the safety catalog.<br />
•	user shall click on any catalog in order to views its full details such as  name, price, functions and  picture <br />
•	The system shall display all details for selected catolog. <br />
•       User shall click at ‘home button’ in order to go back to home Screen.<br />
•       The system shall refresh back to home Screen<br />
 
2.4.2	Alternative Flow<br />		
	  No Alternative Flow.

2.4.3	Exceptional Flow<br />
  	  No Exceptional Flow.	

2.5	 POST-CONDITIONS<br />
	 Not Applicable.

2.6	 RULE(S)<br />
       	Not Applicable.

2.7	 CONSTRAINT(S)<br />
	Not Applicable.	<br />
<br />
<br />
<br />
<br />
3	USE CASE: VIEW PROMOTIONS(EHS_02)


(<img src="http://yuml.me/diagram/usecase/[user]-(view promotions)" >)<br />




3.1	 BRIEF DESCRIPTION<br />
This use case is enable user to view promotions that consists of all promotions  safety items in the system.<br />

3.2	 PRE-CONDITIONS<br />
	user must visit the system.<br />
<br />	
3.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on user's demand).<br />
<br />
3.4	 FLOW OF EVENTS<br />
3.4.1	Basic Flow (EHS_03_01)<br />
•	user shall click at ‘view promotions button’ on Main Menu Screen.<br />
•	The system shall display all the promotions items in a templates.<br />
•	user also can see the promotion items details<br />
•       User shall click at ‘home button’ in order to go back to home Screen.<br />
•       The system shall refresh back to home Screen<br />
 
3.4.2	Alternative Flow<br />		
	  No Alternative Flow.

3.4.3	Exceptional Flow<br />
  	  No Exceptional Flow.	

3.5	 POST-CONDITIONS<br />
	 Not Applicable.

3.6	 RULE(S)<br />
       	Not Applicable.

3.7	 CONSTRAINT(S)<br />
	Not Applicable.	<br />
<br />
<br />
<br />
<br />
4	USE CASE: MANAGE ITEM (EHS_04)

 (<img src="http://yuml.me/diagram/usecase/[admin]-(manage item info)" >)<br />



4.1	 BRIEF DESCRIPTION<br />
This use case is enable admin to manage item in the system.<br />
<br />

4.2	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on admin’s demand).<br />
<br />
4.3	 FLOW OF EVENTS<br />
4.3.1	Basic Flow (EHS_04_01)<br />
•	Admin shall click ‘manage item info button’ at Main Menu Screen.<br />
•	The system shall display the Manage Item Screen.<br />
•	Admin shall add new item entry’s descriptions such as item’s code, name, price, functions, picture and quantity into item list of the system. 
(A-1: Delete Item) (A-2: Update Item) (A-3: Search Item)<br /> 
•	The system shall add and save new item entry and its descriptions into the system. (E-1: Incomplete Info)<br />
•	Admin shall click ’home button’ in order to go back to Main Menu Screen.<br />
•	The system shall display back to Main Menu Screen.<br />
4.3.2	Alternative Flow<br />		
	  A-1: Delete Item. (EHS_04_02)<br />
•	Admin can click ‘delete button’ in order to delete item from item list.<br />
•	The system shall delete that item from item list. <br />
	
<br />
<br />

	A-2: Update Item. (EHS_04_03)<br />
•	Admin can click ‘update button’ in order to update item’s descriptions such as name, price, functions, picture and its quantity.<br />
•	The system shall save item’s updates information into item list of the system.<br /> 
<br />
<br />	
	  A-3: Search Item. (EHS_04_04)<br />
•	User can insert item’s id then click ‘search button’ to search and retrieves item’s information from item list.<br />
•	The system shall search for the item from item list of system based on item’s id that inserted by customer. (E-2: Item is Not Found)<br />
•	The system shall display that item’s full descriptions for user view.<br />
<br />
<br />
4.3.3	Exceptional Flow<br />
E-1: Incomplete Info. (EHS_04_05)<br />
The system shall display an error message “Incomplete Info!” if admin not complete all the details that required during updating item’s information.<br />
<br />
<br />
E-2: Item is Not Found. (EHS_06_07)<br />
The system shall display an error message “Item Not Found!” if item that search by user is not available in the item list of the system. <br />

4.4	POST-CONDITIONS<br />
	 Not Applicable.<br />

4.5	 RULE(S)<br />
Admin can only updates the item’s information after adding item in item list 	of the system.<br />

4.6	 CONSTRAINT(S)<br />
		Not Applicable.<br />
