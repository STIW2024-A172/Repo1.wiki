1	USE CASE: ADD PRODUCTS(EHS_01)

(<img src="http://yuml.me/diagram/usecase/[ADMIN]-(ADD PRODUCT)" >)<br />

1.1	 BRIEF DESCRIPTION<br />
This use case is enable admin to add products that consists of all safety items in the system.<br />

1.2	 PRE-CONDITIONS<br />
	admin must register at the system.<br />
<br />	
1.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on admin's demand).<br />
<br />
1.4	 FLOW OF EVENTS<br />
1.4.1	Basic Flow (EHS_02_01)<br />
• Admin shall click at ‘Add item button’ on Main Menu Screen.<br />
• The system shall display the second page which is add item list.<br />
• Admin shall click on items name with details then click add item.<br /> 
• The item will be added to the list by the system.<br /> 
• Admin shall click at ‘home button’ in order to go back to home Screen.<br />
• The system shall refresh back to home Screen.<br />

 
1.4.2	Alternative Flow<br />		
	  No Alternative Flow.

1.4.3	Exceptional Flow<br />
  	  No Exceptional Flow.	

1.5	 POST-CONDITIONS<br />
	 Not Applicable.

1.6	 RULE(S)<br />
       	Admin can only add the item’s information on the system.<br />

1.7	 CONSTRAINT(S)<br />
	Not Applicable.	<br />
<br />
<br />
<br />
<br />

2	USE CASE:UPDATE PRODUCT/ITEM (EHS_02)


(<img src="http://yuml.me/diagram/usecase/[ADMIN]-(UPDATE PRODUCT)" >)<br />




2.1	 BRIEF DESCRIPTION<br />
This use case is enable the admin to update the item/products from the list that consists of all safety items in the system.<br />

2.2	 PRE-CONDITIONS<br />
	admin must register at the system.<br />
<br />	
4.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on admin's demand).<br />
<br />
2.4	 FLOW OF EVENTS<br />
2.4.1	Basic Flow (EHS_02_01)<br />
• Admin shall click at ‘view items button’ on Main Menu Screen.<br />
• The system shall display all the safety list.<br />
• Admin shall click on any item/product in order to view and update its full details.<br />  
• The system shall display the updated item/product on the list.<br />  
• Admin shall click at ‘home button’ in order to go back to home Screen.<br />
• The system shall refresh back to home Screen.<br />

 
2.4.2	Alternative Flow<br />		
	  No Alternative Flow.

2.4.3	Exceptional Flow<br />
  	  No Exceptional Flow.	

2.5	 POST-CONDITIONS<br />
	 Not Applicable.

2.6	 RULE(S)<br />
       Admin can only updates the item’s information after adding item in item list of the system.<br />

2.7	 CONSTRAINT(S)<br />
	Not Applicable.	<br />
<br />
<br />
<br />
<br />
3	USE CASE: DELETE PRODUCT/ITEM(EHS_03) 

(<img src="http://yuml.me/diagram/usecase/[ADMIN]-(DELETE PRODUCT)" >)<br />




3.1	 BRIEF DESCRIPTION<br />
This use case is enable admin to delete product/item from items list in the system.<br />

3.2	 PRE-CONDITIONS<br />
	Admin must register at the system.<br />
<br />	
3.3	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on admin's demand).<br />
<br />
3.4	 FLOW OF EVENTS<br />
3.4.1	Basic Flow (EHS_03_01)<br />
• Admin shall click at ‘view product/item button’ on Main Menu Screen.<br />
• The system shall display all the items in a templates.<br />
• Admin must click on ‘delete item’ and choose the item to delete.<br />
• User shall click at ‘home button’ in order to go back to home Screen.<br />
• The system shall refresh back to home Screen.<br />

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
4	USE CASE: VIEW PRODUCT/ITEM  (EHS_04)

 (<img src="http://yuml.me/diagram/usecase/[USER]-(VIEW PRODUCT)" >)<br />



4.1	 BRIEF DESCRIPTION<br />
This use case is enable user to view product/item that consists of all safety items in the system.<br />
<br />

4.2	 CHARACTERISTIC OF ACTIVATION<br />
 Event Driven (on user’s demand).<br />
<br />
4.3	 FLOW OF EVENTS<br />
4.3.1	Basic Flow (EHS_04_01)<br />
• user shall click at ‘view products button’ on Main Menu Screen.<br />
• The system shall display all the safety equipments.<br />
• user shall click on any items in order to views its full descriptions such as name.<br /> 
• The system shall display all descriptions for selected safety equipment.<br /> 
• User shall click at ‘home button’ in order to go back to home Screen.<br />
• The system shall refresh back to home Screen.<br />

4.3.2	Alternative Flow<br />
No Alternative Flow.		
		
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
