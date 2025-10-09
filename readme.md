# MongoDB Questions

## Table of Contents

1. [CRUD Basics](#topic-1-crud-basics) (Q1-Q20)
2. [Comparison Operators](#topic-2-comparison-operators) (Q21-Q40)
3. [Logical Operators](#topic-3-logical-operators) (Q41-Q60)
4. [Element Operators](#topic-4-element-operators) (Q61-Q80)
5. [Update Operators](#topic-5-update-operators) (Q81-Q100)
6. [Array Operators](#topic-6-array-operators) (Q101-Q140)
7. [Aggregation Operators / Basics](#topic-7-aggregation-operators-basics) (Q141-Q200)

---

## Topic 1: CRUD Basics

### Q1. What is the difference between a collection and a document in MongoDB?

### Q2. Write a query to insert a single document into the students collection with fields name, age, and course.

### Q3. Write a query to insert multiple student documents at once.

### Q4. Write a query to fetch all documents from the employees collection.

### Q5. Write a query to fetch one document where the name is "Ravi".

### Q6. What is the difference between find() and findOne() in MongoDB?

### Q7. Write a query to update one employee's role from "Intern" to "Junior Developer".

### Q8. Write a query to update multiple employees whose department is "HR" and set their status as "Active".

### Q9. Write a query to delete one document where the name is "Amit".

### Q10. Write a query to delete all employees where role is "Intern".

### Q11. Write a query to count the number of employees in a collection.

### Q12. Write a query to fetch only the name and salary fields of all employees.

### Q13. Write a query to sort all employees by salary in ascending order.

### Q14. Write a query to fetch the top 5 highest paid employees.

### Q15. Write a query to find employees who have a department field.

### Q16. What is the difference between insertOne and insertMany?

### Q17. Write a query to update an employee document and add a new field joiningYear.

### Q18. Write a query to replace an existing document in the students collection.

### Q19. What is the difference between deleteOne and deleteMany?

### Q20. Explain with an example how projection works in MongoDB queries.

---

## Topic 2: Comparison Operators

### Q21. Write a query to find all employees whose salary is equal to 40,000.

### Q22. Write a query to find employees whose salary is not equal to 50,000.

### Q23. Write a query to find students whose age is greater than 20.

### Q24. Write a query to find students whose age is less than 18.

### Q25. Write a query to find employees whose salary is greater than or equal to 70,000.

### Q26. Write a query to find employees whose salary is less than or equal to 25,000.

### Q27. Write a query to find employees whose department is either "HR" or "Finance".

### Q28. Write a query to find employees whose department is not in ["HR", "Finance"].

### Q29. Write a query to find employees with joiningYear greater than 2020 and salary greater than 50,000.

### Q30. Write a query to find students with marks less than 40.

### Q31. Write a query to find products where price equals 999.

### Q32. Write a query to find products whose price is not equal to 500.

### Q33. Write a query to find books whose pages are greater than 300.

### Q34. Write a query to find books whose pages are less than or equal to 200.

### Q35. Write a query to find movies released after 2020.

### Q36. Write a query to find movies released before 2010.

### Q37. Write a query to find customers whose age is between 25 and 40.

### Q38. Write a query to find orders whose amount is not in [1000, 2000, 3000].

### Q39. Write a query to find employees who joined before 2015 and have a salary greater than 60,000.

### Q40. Explain the difference between $in and $nin with examples.

---

## Topic 3: Logical Operators

### Q41. What is the purpose of logical operators in MongoDB?

### Q42. Write a query to find employees whose department is "IT" and salary greater than 50,000.

### Q43. Write a query to find employees whose department is "Sales" or salary less than 30,000.

### Q44. Write a query to find employees who are not in the "HR" department.

### Q45. Write a query to find employees who are neither in "Finance" nor in "Operations".

### Q46. Explain the difference between $and and $or operators.

### Q47. Write a query using $and with multiple conditions: employees with age > 25, department = "IT", and salary > 60,000.

### Q48. Write a query using $or to find students with marks < 35 or attendance < 75.

### Q49. Write a query using $nor to exclude employees with role = "Manager" or role = "Lead".

### Q50. Write a query to find employees whose joiningYear is not greater than 2020.

### Q51. Write a query using $not to find products whose price is not greater than 1000.

### Q52. Write a query using $and and $or together. Example: employees with department = "IT" and (salary > 60,000 or age < 30).

### Q53. Write a query to find all employees whose role is not "Intern".

### Q54. Explain with an example how $nor works in MongoDB.

### Q55. Write a query using $not on a regular expression (find names not starting with "A").

### Q56. Write a query using $and to find students with marks between 50 and 80.

### Q57. Write a query using $or to find customers from "Delhi" or "Mumbai".

### Q58. Write a query using $nor to exclude orders where status is "Delivered" or "Cancelled".

### Q59. Write a query using $and to fetch employees who joined before 2018 and have salary > 70,000.

### Q60. What is the difference between $not and $nor in MongoDB?

---

## Topic 4: Element Operators

### Q61. What does the $exists operator do?

### Q62. Write a query to find employees where the email field exists.

### Q63. Write a query to find employees where the phone field does not exist.

### Q64. Write a query to find documents where the field address exists.

### Q65. Write a query to find products where the field discount does not exist.

### Q66. What does the $type operator do?

### Q67. Write a query to find documents where the field age is of type int.

### Q68. Write a query to find documents where the field salary is of type double.

### Q69. Write a query to find documents where the field createdAt is of type date.

### Q70. Write a query to find documents where the field tags is of type array.

### Q71. Write a query using $exists: true for department.

### Q72. Write a query using $exists: false for status.

### Q73. Write a query using $type to find employees whose email is a string.

### Q74. Write a query using $type to find employees whose contactNo is stored as a number.

### Q75. Write a query using $exists and $type together (e.g., field exists and is string).

### Q76. Explain the difference between $exists and $type.

### Q77. Write a query to find documents where the field active exists and is a boolean.

### Q78. Write a query to find customers where the field location is missing.

### Q79. Write a query to find products where the price field exists and is stored as double.

### Q80. Write a query to find students whose rollNo field exists and is an integer.

---

## Topic 5: Update Operators

### Q81. What is the use of the $set operator?

### Q82. Write a query to update an employee's salary to 60,000 using $set.

### Q83. Write a query to add a new field status: "Active" in all employees using $set.

### Q84. What is the difference between $set and $unset?

### Q85. Write a query to remove the middleName field from all documents.

### Q86. Write a query to rename the field dept to department in all employee documents.

### Q87. Write a query using $currentDate to update the lastModified field.

### Q88. Write a query to increase all employees' salary by 10,000 using $inc.

### Q89. Write a query to decrease students' marks by 5 using $inc.

### Q90. Write a query to multiply all product prices by 2 using $mul.

### Q91. Write a query to set the minimum salary as 30,000 for employees using $min.

### Q92. Write a query to set the maximum discount as 50 for all products using $max.

### Q93. Write a query using $set and $currentDate together.

### Q94. Write a query to update one employee's role to "Manager" only if salary is less than 50,000 using $min.

### Q95. Write a query to update one product's price to 100 only if current price is higher using $min.

### Q96. Write a query to update a document and add multiple new fields at once using $set.

### Q97. Write a query to update an employee and remove multiple fields using $unset.

### Q98. Write a query to multiply all employees' bonus by 1.5 using $mul.

### Q99. Write a query to increment the loginCount of a user by 1 each time they log in.

### Q100. What is the difference between $inc, $mul, $min, and $max operators?

---

## Topic 6: Array Operators

### Q101. What is the purpose of the $push operator?

### Q102. Write a query to add "MongoDB" to the skills array of one employee.

### Q103. Write a query to add multiple skills (["Node.js", "Express"]) to the skills array using $push with $each.

### Q104. What is the difference between $push and $addToSet?

### Q105. Write a query to add "JavaScript" to skills only if it does not already exist.

### Q106. Write a query to remove the last element from the skills array using $pop.

### Q107. Write a query to remove the first element from the skills array using $pop.

### Q108. Write a query to remove "Python" from the skills array using $pull.

### Q109. Write a query to remove multiple values (["C", "C++"]) from the skills array using $pullAll.

### Q110. Write a query to insert multiple values at once in an array with $push and $each.

### Q111. Write a query to insert "React" at the first position in skills array using $position.

### Q112. Write a query to keep only the first 3 elements of skills array using $slice.

### Q113. Write a query to combine $push, $each, $position, and $slice together.

### Q114. What is the difference between $push with $each and $addToSet with $each?

### Q115. Write a query using $elemMatch to find employees who have a projects array where one project has status: "Completed" and budget > 50000.

### Q116. Write a query to update a specific element inside an array using the positional $ operator.

### Q117. Write a query to update all elements in an array using the positional $[] operator.

### Q118. Write a query to update array elements matching a condition using $[<identifier>].

### Q119. Write a query to add a tag "urgent" to all orders with status "Pending".

### Q120. Write a query to remove all elements from an array that are less than 10 using $pull.

### Q121. Write a query using $addToSet with $each to insert multiple unique skills.

### Q122. Write a query using $push with $slice to maintain only the last 5 login timestamps.

### Q123. Write a query using $push with $position: 0 to always insert at the beginning of an array.

### Q124. Write a query using $pop to remove the oldest timestamp from a log array.

### Q125. Write a query to delete an array field completely.

### Q126. What is the difference between $elemMatch in find queries vs. update queries?

### Q127. Write a query to count how many elements are in the skills array.

### Q128. Write a query to find documents where the skills array has "Node.js" as one of its elements.

### Q129. Write a query to find documents where the skills array contains both "JavaScript" and "MongoDB".

### Q130. Write a query to find documents where the skills array has exactly 3 elements.

### Q131. Write a query to update the second element in an array using array index.

### Q132. Write a query to update multiple specific elements of an array using filters.

### Q133. Write a query to append multiple values but also ensure max array length using $slice.

### Q134. Write a query using $addToSet to ensure duplicate values never enter the skills array.

### Q135. Write a query to replace the entire skills array with a new array ["MongoDB", "Express", "React", "Node.js"].

### Q136. Write a query to sort the elements of an array inside a document.

### Q137. Write a query to update all array elements where value < 50 and multiply them by 2.

### Q138. Write a query to remove all null values from an array field.

### Q139. Write a query to push multiple objects into an orders array.

### Q140. Write a query using $pull to remove all orders from an array where status = "Cancelled".

---

## Topic 7: Aggregation Operators / Basics

### Q141. What is aggregation in MongoDB?

### Q142. Name at least three stages of MongoDB aggregation pipeline.

### Q143. Write a query using `$match` to filter employees with `salary > 50000`.

### Q144. Write a query using `$project` to include only `name` and `department` fields.

### Q145. What is the difference between `$match` in aggregation vs `find()`?

### Q146. Write a query using `$group` to find total salary of all employees.

### Q147. Write a query using `$group` to find average salary per department.

### Q148. Explain the purpose of `$sort` in aggregation.

### Q149. Write a query to sort employees by `salary` in descending order using aggregation.

### Q150. Write a query using `$limit` to get top 5 highest-paid employees.

### Q151. Write a query using `$skip` to ignore first 10 documents in aggregation.

### Q152. Write a query combining `$match` and `$group` to count employees in each department.

### Q153. Write a query to add a new field `bonus: 5000` to all documents using `$addFields`.

### Q154. Explain the difference between `$addFields` and `$project`.

### Q155. Write a query to rename a field `dept` to `departmentName` using `$project`.

### Q156. Write a query using `$unwind` to deconstruct `skills` array for aggregation.

### Q157. Write a query to find total number of skills each employee has using `$unwind` + `$group`.

### Q158. Explain how `$count` stage works in aggregation.

### Q159. Write a query to count number of employees with `salary > 50000` using aggregation.

### Q160. Write a query combining `$match` + `$group` + `$sort` to find departments with max total salary.

### Q161. Explain `$first` and `$last` operators in `$group`.

### Q162. Write a query using `$group` to find min and max salary per department.

### Q163. Write a query to concatenate `firstName` and `lastName` using `$concat` in `$project`.

### Q164. Write a query using `$substr` to get first 3 letters of `name` field.

### Q165. Write a query to filter employees with `skills` array size greater than 3 using `$expr` in `$match`.

### Q166. Write a query using `$sum` in `$group` to calculate total project budgets per department.

### Q167. Write a query using `$avg` in `$group` to calculate average experience per department.

### Q168. Write a query using `$push` in `$group` to list all employee names per department.

### Q169. Write a query using `$addToSet` in `$group` to list unique skills per department.

### Q170. Write a query to sort employees by `department` and then by `salary` using `$sort` stage.

### Q171. Write a query using `$project` to exclude `_id` field from output.

### Q172. Write a query using `$match` with multiple conditions using `$and` inside aggregation.

### Q173. Write a query using `$facet` to get total employees and average salary in one aggregation.

### Q174. Write a query using `$bucket` to categorize employees into salary ranges.

### Q175. Explain difference between `$bucket` and `$bucketAuto`.

### Q176. Write a query using `$bucketAuto` to divide employees into 4 salary groups automatically.

### Q177. Write a query using `$merge` to save aggregation output into a new collection.

### Q178. Write a query using `$replaceRoot` to replace document root with a subdocument.

### Q179. Write a query using `$sample` to select 5 random employees.

### Q180. Write a query combining `$unwind` + `$group` to count number of employees per skill.

### Q181. Explain difference between `$project` and `$addFields` in practical aggregation.

### Q182. Write a query to add a calculated field `tax: salary*0.1` using `$addFields`.

### Q183. Write a query to remove a field `tempField` in aggregation using `$project`.

### Q184. Write a query using `$count` to count employees per department after `$match`.

### Q185. Explain how `$expr` helps to compare fields in aggregation pipeline.

### Q186. Write a query to find employees where `salary > bonus` using `$expr`.

### Q187. Write a query using `$redact` to hide employees with `salary < 30000`.

### Q188. Write a query using `$lookup` to join `employees` with `departments` collection.

### Q189. Write a query using `$unwind` after `$lookup` to flatten joined documents.

### Q190. Write a query to group employees by department after `$lookup`.

### Q191. Write a query using `$count` to get total documents after `$lookup`.

### Q192. Write a query using `$project` to include only joined department name and employee name.

### Q193. Explain `$mergeObjects` in aggregation with an example.

### Q194. Write a query using `$addFields` + `$mergeObjects` to combine `address` fields.

### Q195. Write a query using `$dateToString` to format `joiningDate` field.

### Q196. Write a query using `$toUpper` and `$toLower` in `$project`.

### Q197. Write a query using `$cond` to create a new field `senior: true` if `experience > 5`.

### Q198. Write a query using `$ifNull` to handle missing `bonus` field.

### Q199. Write a query using `$round` to round salary to nearest 100.

### Q200. Write a query combining `$match` + `$group` + `$sort` + `$limit` to find top 3 highest-earning departments.
