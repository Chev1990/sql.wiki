Welcome to the sql wiki!
/*Hierarchical Queries

CONNECT_BY_ISLEAF. Его можно использовать так же, как LEVEL. В этом псевдостолбце напротив каждой строки проставляется 0 или 1. 
Если есть потомки – проставится 0. Если потомков нет, такой узел в дереве называется “листом”, тогда и значение в поле CONNECT_BY_ISLEAF будет равно 1.
*/
SELECT level,
    CONNECT_BY_ISLEAF as IsLeaf,
    PRIOR manager_id as Parent, 
    CONNECT_BY_ROOT manager_id as Root,
    employee_id, manager_id, job_id
FROM hr.employees 
START WITH manager_id is null
CONNECT BY PRIOR employee_id = manager_id; 

WITH RECURSIVE subordinates AS (
    SELECT emp.employee_id, emp.manager_id
    FROM hr.employees emp
    WHERE emp.manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.manager_id
    FROM hr.employees e
    where e.employee_id IN (SELECT manager_id
		FROM hr.employees)
    )

SELECT * FROM subordinates;
/*generating numbers */
SELECT rownum as rn FROM dual
 CONNECT BY level <= 5;
