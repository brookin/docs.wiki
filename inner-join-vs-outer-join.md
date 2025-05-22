在 Hive 中，LEFT JOIN 和 LEFT OUTER JOIN 在功能上是完全等价的，它们都会返回左表中的所有记录，以及右表中匹配的记录。如果右表中没有匹配的记录，则结果中右表的字段值会被填充为 NULL。


在 Hive（以及一般的 SQL 数据库）中，`INNER JOIN` 和 `OUTER JOIN` 是两种基本的连接操作，它们的主要区别在于如何处理未匹配的记录。下面从多个方面详细对比这两种连接方式：

### 核心区别
| **连接类型** | **匹配方式** | **结果特点** |
| --- | --- | --- |
| **INNER JOIN** | 只保留左右表中**完全匹配**的记录 | 结果行数 ≤ 较小表的行数 |
| **OUTER JOIN** | 除匹配记录外，还保留至少一个表中的**未匹配记录** | 结果行数 ≥ 匹配记录数 |

### 详细对比

#### 1. INNER JOIN（内连接）
- **功能**：只返回两个表中满足连接条件的记录，丢弃所有未匹配的记录。
- **语法**：
  ```sql
  SELECT *
  FROM table1
  INNER JOIN table2 ON table1.key = table2.key;
  
  -- 简写形式（省略 INNER）
  SELECT *
  FROM table1
  JOIN table2 ON table1.key = table2.key;
  ```
- **示例**：
  ```sql
  -- 假设 employees.dept_id 和 departments.dept_id 匹配
  SELECT e.emp_id, e.emp_name, d.dept_name
  FROM employees e
  JOIN departments d ON e.dept_id = d.dept_id;
  ```
- **结果特点**：
  - 如果某条记录在左表或右表中没有匹配项，则不会出现在结果中。
  - 结果集的大小取决于两个表中匹配的记录数量。

#### 2. OUTER JOIN（外连接）
外连接又分为三种类型，主要区别在于如何处理未匹配的记录：

##### 2.1 LEFT OUTER JOIN（左外连接）
- **功能**：返回左表的**所有记录**，以及右表中匹配的记录。右表中未匹配的字段用 `NULL` 填充。
- **语法**：
  ```sql
  SELECT *
  FROM table1
  LEFT OUTER JOIN table2 ON table1.key = table2.key;
  
  -- 简写形式（省略 OUTER）
  SELECT *
  FROM table1
  LEFT JOIN table2 ON table1.key = table2.key;
  ```
- **示例**：
  ```sql
  SELECT e.emp_id, e.emp_name, d.dept_name
  FROM employees e
  LEFT JOIN departments d ON e.dept_id = d.dept_id;
  ```
- **结果特点**：
  - 左表的所有记录都会保留，无论是否匹配。
  - 右表中无匹配的字段显示为 `NULL`。

##### 2.2 RIGHT OUTER JOIN（右外连接）
- **功能**：返回右表的**所有记录**，以及左表中匹配的记录。左表中未匹配的字段用 `NULL` 填充。
- **语法**：
  ```sql
  SELECT *
  FROM table1
  RIGHT OUTER JOIN table2 ON table1.key = table2.key;
  
  -- 简写形式（省略 OUTER）
  SELECT *
  FROM table1
  RIGHT JOIN table2 ON table1.key = table2.key;
  ```
- **结果特点**：
  - 右表的所有记录都会保留，无论是否匹配。
  - 左表中无匹配的字段显示为 `NULL`。

##### 2.3 FULL OUTER JOIN（全外连接）
- **功能**：返回左右表的**所有记录**，匹配的记录合并，未匹配的字段用 `NULL` 填充。
- **语法**：
  ```sql
  SELECT *
  FROM table1
  FULL OUTER JOIN table2 ON table1.key = table2.key;
  
  -- 简写形式（省略 OUTER）
  SELECT *
  FROM table1
  FULL JOIN table2 ON table1.key = table2.key;
  ```
- **结果特点**：
  - 左右表的所有记录都会保留。
  - 无匹配的字段显示为 `NULL`。

### 示例对比
假设有以下两个表：
```sql
-- 员工表
employees:
+--------+------------+---------+
| emp_id | emp_name   | dept_id |
+--------+------------+---------+
| 1      | Alice      | 101     |
| 2      | Bob        | 102     |
| 3      | Charlie    | NULL    |
+--------+------------+---------+

-- 部门表
departments:
+---------+-------------+
| dept_id | dept_name   |
+---------+-------------+
| 101     | HR          |
| 102     | IT          |
| 103     | Finance     |
+---------+-------------+
```

#### 不同连接的结果对比
| **连接类型** | **结果** |
| --- | --- |
| **INNER JOIN** | `(1, Alice, 101, HR)`<br>`(2, Bob, 102, IT)` |
| **LEFT JOIN** | `(1, Alice, 101, HR)`<br>`(2, Bob, 102, IT)`<br>`(3, Charlie, NULL, NULL)` |
| **RIGHT JOIN** | `(1, Alice, 101, HR)`<br>`(2, Bob, 102, IT)`<br>`(NULL, NULL, 103, Finance)` |
| **FULL JOIN** | `(1, Alice, 101, HR)`<br>`(2, Bob, 102, IT)`<br>`(3, Charlie, NULL, NULL)`<br>`(NULL, NULL, 103, Finance)` |

### 性能考虑
- **INNER JOIN**：通常比外连接更高效，因为只需处理匹配的记录。
- **OUTER JOIN**：由于需要保留未匹配的记录，可能会产生更多数据，尤其是 `FULL JOIN`。

### 适用场景
- **INNER JOIN**：当只需要两个表的交集数据时使用，例如：
  - 从订单表和用户表中查询已下单的用户信息。
- **LEFT JOIN**：当需要保留左表的所有数据，同时获取右表的关联信息时使用，例如：
  - 查询所有员工及其所属部门（即使员工没有部门）。
- **RIGHT JOIN**：与 `LEFT JOIN` 类似，但保留右表的所有数据，实际中较少使用，通常可以通过交换表的顺序用 `LEFT JOIN` 替代。
- **FULL JOIN**：当需要保留两个表的所有数据时使用，例如：
  - 合并两个有部分重叠数据的表。

下面是一个包含上述示例代码的完整代码块，你可以在 Hive 环境中执行这些 SQL 语句来验证结果：

    