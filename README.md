# goit-rdb-hw-05  
 **Task 1**  
 Screenshot p1  
 Code:  
 SELECT od.*,   
(SELECT o.customer_id   
FROM orders o  
WHERE od.order_id=o.id) as customer_id  
FROM order_details od;  

 **Task 2**  
 Screenshot p2  
 Code:  
 select od.*   
from order_details od  
where od.order_id in (select o.id from orders o where o.shipper_id=3);  

 **Task 3**  
 Screenshot p3   
 Code:    
 select od.order_id, avg(od.quantity) as avg_quantity  
from (select * from order_details where quantity>10) as od  
group by od.order_id;  

 **Task 4**   
 Screenshot p4   
 Code:    
 with od as   
(select * from order_details where quantity>10)  
select od.order_id, avg(od.quantity) as avg_quantity  
from od   
group by od.order_id;   

 **Task 5**   
 Screenshot p5   
 Code:  
 drop function if exists test_fn;  
delimiter //  
create function test_fn(input_1 float, input_2 float)  
returns float  
deterministic  
no sql  
begin  
	declare result float;  
    if (input_2=0) then  
		set result=0.0;  
	else   
		set result=input_1 / input_2;  
	end if;  
    return result;  
end //  
  
delimiter ;  
  
select od.id, od.quantity, test_fn(od.quantity, 2.5) as fn_result  
from order_details od;  

