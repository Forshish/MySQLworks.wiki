Welcome to the MySQLworks wiki!
In this 1st work, we are goin' to learn some SQL based case studies;
  Suppose there is a online food delivery firm named "Swiggy" which connect customers to local by restaurants for their orders.
Problem 1: Using MySQL query, find customers who have never ordered any food from any restaurants.
Problem 2: Calculate average price of dishes. 
Problem 3: Find top restaurants w.r.t number of orders for a given month.
Problem 4: Find restaurants with monthly sales is greater than Rs X (say).

Approach:  Schema Design: 
          -we have "customers" & "orders" so, a customer could place "many" orders and also "orders" could be placed by many "customers"
           therefore, it's a "MANY-MANY" kind of relation. Thus we need three table to show the relationship. (NOTE: 3 tables are needed to make in any 
           "MANY-MANY" relation).
          We have to create TABLE1 "ORDERS", TABLE2 "RESTAURANTS", TABLE3 "USERS/CUSTOMER"

....
