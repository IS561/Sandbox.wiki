# Assignment 2 of Yixin Zhang

Overall the work has well constructed an alomost complete system model with some little flaws. Here are my confusions and advices for the work of Group 3. One premise is that all facts and information are about Harvard University employment.

## About Entity Classes:
- Employment Position: Why does it refer to type of employment? It’s not corresponding to its attributes. And I think “job position” is also important for this system, but it doesn’t appear. Maybe both “type of employment” and “job position” should be modeled as entity classes.
- Salary: Maybe it’s better to add “employee” as an attribute, because even for the same position, it’s common that different people might get different salaries for a number of reasons. Adding this attribute can help avoid possible ambiguity.
- Employer: If only Harvard University is the instance of employer, it’s not proper as an entity class.
- Eployee: The attribute title is not in entity classes and without description. Type of employment is also needed as the main purpose of the system: determining which employment categories an employee at Harvard belongs to.
- Contract: The attribute “form” is not clear. Maybe it’s better to specify the value type of it.
- Policy: what’s working position? Is it employment position? Then why type of employment is also specified as an attribute here while employment position has description that “Employment position refers to the type of employment”?

## About Relationships:
- HOLDS:

It’s true that one employee might hold multiple employment positions. However, there also exist situations that several people work on the same job position or they have the same type of employments. So, whatever the entity class “Employment Position” is, it should be a many-to-many relationship from my point of view.

- DETERMINED BY:

I don’t think it appropriate to say that the cardinality of this relationship is 1-to-1. The domain of this relationship is salary, which has a specific amount. However, one job position might have various payments in our real life usually. Also, the “Types of Employment” file only specifies the rough salary rate for all types of employment. For example, for “Paid Co-op Students and Interns”, no specific amount is referred. Instead, only a very general description “The salary rate for a Co-op student or Interns should generally be within the range of other employees with comparable responsibilities” is provided. From this, we can infer that one job position or one type of employment can have various salaries. On the other hand, different employment positions can happen to have multiple salaries. So, the cardinality should be many-to-many.

It’s also strange to describe this relationship as “determined by” as salary is not only related to employment position, but also other possible reasons. For example, for “Paid Co-op Students and Interns”, it can also be related to departments.

- PAYS:

It’s a bit ambiguous here, which is mainly caused by the domain “Employer” not appropriately defined. As mentioned before, if Harvard University is the only instance of “Employer” class, it’s proper to model it as an entity class. The cardinality of this relationship is specified as many-to-many, but there’s only Harvard University for domain, which is confusing.

- EARNS:

As “Salary” has no attribute “Employee”, it’s possible that multiple employees earn the same salary, especially for those who work as same positions. So it might be a many-to-1 relationship here because “Salary” is not very clearly defined.

- EQUAL OR GREATER AMOUNT:

Why is this important for classifying an employee to a type of employment?

- HAS:

It’s possible for multiple departments to provide the same type of employment, or same position. For example, academic advisors for each department. So, it might be many-to-many cardinality.

- ISSUED BY:

One department can issue many salaries. It might be better as many-to-1.

- EMPLOYS:

I think this relationship is strange. If the department pays, it should be the “employer”; else it’s only the working group of an employee. And for this domain and codomain, it’s strange to name this relationship as EMPLOYS.

- REGULATE:

If it’s 1-to-many relationship, then there’s only one policy, which is not proper to be made as an entity class. So it might be many-to-many here, which means many policies can regulate employees.

- GUIDE:

Similar issue as REGULATE. Maybe it’s better as many to many as each employee will sign a contract with the employer and there are many policies to guide.

