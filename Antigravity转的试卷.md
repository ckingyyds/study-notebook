# 大模型班级技术摸底考试

**北大青鸟合肥一元校区**  
**（满分 100 分）**

> 本卷闭卷作答，选择题把所选字母填入题后括号内；填空题在横线上作答；简答题和编程题写在对应的作答区内。编程题须手写代码，结构完整、缩进清晰，缩进单位自定但全题保持一致。

---

## 一、单项选择题（共 20 小题，每小题 2 分，共 40 分）

1. 下列 Python 数据类型中，属于不可变类型的是（    ）
   - A. 列表（`list`）
   - B. 字典（`dict`）
   - C. 集合（`set`）
   - D. 元组（`tuple`）

2. 表达式 `[1, 2, 3, 4][1:3]` 的结果是（    ）
   - A. `[1, 2]`
   - B. `[2, 3]`
   - C. `[2, 3, 4]`
   - D. `[1, 2, 3]`

3. 读取字典中可能不存在的键，又不希望抛出异常，应使用（    ）
   - A. `d['nokey']`
   - B. `d.get('nokey')`
   - C. `d.fetch('nokey')`
   - D. `d.index('nokey')`

4. 下列循环能依次输出 0、1、2 的是（    ）
   - A. `for i in range(3): print(i)`
   - B. `for i in range(1, 3): print(i)`
   - C. `for i in range(3, 0, -1): print(i)`
   - D. `for i in range(0, 3, 2): print(i)`

5. 下列代码执行后，两次 `print` 的输出分别是（    ）

   ```python
   def add(item, box=[]):
       box.append(item)
       return box

   print(add(1))
   print(add(2))
   ```

   - A. `[1]` 与 `[2]`
   - B. `[1]` 与 `[1]`
   - C. `[1]` 与 `[1, 2]`
   - D. 两次都抛出 `TypeError`

6. Django 项目中，负责把请求的 URL 分派到对应视图函数或视图类的文件是（    ）
   - A. `models.py`
   - B. `urls.py`
   - C. `settings.py`
   - D. `admin.py`

7. 已知模型 `Article` 有字段 `status`（1 表示已发布）和 `author`，查询 `Article.objects.filter(status=1).exclude(author='admin')` 返回的是（    ）
   - A. `status` 为 1 且 `author` 不为 `admin` 的记录
   - B. `status` 为 1 或 `author` 不为 `admin` 的记录
   - C. `status` 不为 1 且 `author` 为 `admin` 的记录
   - D. `author` 字段不为空的记录

8. 修改模型字段后，要把表结构同步到数据库，正确的命令顺序是（    ）
   - A. `migrate` → `makemigrations`
   - B. `makemigrations` → `migrate`
   - C. `collectstatic` → `migrate`
   - D. `runserver` → `makemigrations`

9. Django 模板中的表单以 POST 方式提交，服务端返回 `403 Forbidden`，最常见的原因是（    ）
   - A. 数据库中没有对应的表
   - B. 视图函数没有写 `return` 语句
   - C. 模型字段缺少 `on_delete` 参数
   - D. 表单中未包含 CSRF 令牌（未写 `csrf_token` 模板标签）

10. 关于 `v-if` 与 `v-show`，说法正确的是（    ）
    - A. 两者都只修改 CSS 的 `display` 属性来控制显示
    - B. `v-show` 通过创建和销毁元素控制显示
    - C. `v-if` 切换时销毁并重建元素（组件），`v-show` 只切换 `display` 样式
    - D. 两者完全等价，可以随意互换

11. 在 Vue 3 的组合式 API（`setup`）中，要让一个数字类型的数据具备响应式，正确做法是（    ）
    - A. 用 `ref(0)` 定义，读写时通过 `.value` 访问
    - B. 用 `reactive(0)` 定义，直接读写
    - C. 用 `computed(0)` 定义，直接读写
    - D. 用 `watch(0)` 定义，直接读写

12. `v-model` 实现的是（    ）
    - A. 父组件向子组件单向传值
    - B. 子组件向父组件派发自定义事件
    - C. 插槽内容的默认分发
    - D. 表单元素与数据之间的双向绑定

13. 关于 `computed` 与 `watch`，说法正确的是（    ）
    - A. `computed` 依赖响应式数据自动重新计算并缓存结果，`watch` 用于监听变化后执行副作用
    - B. `computed` 可以直接发起异步请求并更新自身结果
    - C. `watch` 只能监听普通变量，不能监听对象
    - D. 两者作用相同，任选其一即可

14. JavaScript 中 `==` 与 `===` 的区别是（    ）
    - A. 两者都不做类型转换，结果总是相同
    - B. `===` 同时比较值和类型，`==` 会先做类型转换再比较
    - C. `==` 同时比较值和类型，`===` 只比较值
    - D. `===` 只能用于数字比较

15. 表达式 `typeof null` 的结果是（    ）
    - A. `'null'`
    - B. `'object'`
    - C. `'undefined'`
    - D. `'number'`

16. 关于 `async` 函数，说法正确的是（    ）
    - A. `async` 函数执行后总是返回一个 `Promise` 对象
    - B. `await` 只能用在普通函数中
    - C. `await` 会让浏览器主线程停止响应
    - D. `async` 函数内部不能使用 `return`

17. 元素设置了 `box-sizing: border-box` 后，`width: 200px` 表示（    ）
    - A. 只包含内容区，内边距和边框另算
    - B. 内容区、内边距和边框的总宽度
    - C. 包含外边距的总宽度
    - D. 只包含内边距的宽度

18. `flex` 布局中，要让子元素在主轴上均匀分布且首尾贴边，应设置（    ）
    - A. `justify-content: space-around`
    - B. `justify-content: space-between`
    - C. `align-items: center`
    - D. `flex-wrap: wrap`

19. 使用 `axios.post('/api/login/', { username: 'a' })` 提交数据时，默认的 `Content-Type` 是（    ）
    - A. `application/x-www-form-urlencoded`
    - B. `multipart/form-data`
    - C. `application/json`
    - D. `text/plain`

20. 在 Linux 中为脚本文件 `test.sh` 增加所有者的可执行权限，正确的命令是（    ）
    - A. `chmod +x test.sh`
    - B. `chown +x test.sh`
    - C. `chgrp +x test.sh`
    - D. `chmod 644 test.sh`

---

## 二、填空题（共 5 小题，每小题 2 分，共 10 分）

21. 执行 `print(3 // 2, 3 % 2)`，输出结果是 ________。

22. Django 中定义数据表结构（字段与约束）的文件是 ________`.py`。

23. Vue 模板中用 `{{ message }}` 把数据显示到页面上的写法，称为 ________。

24. 下面代码用于求 1 到 100 的整数之和，请补全横线处的内容。

    ```python
    total = 0
    for i in range(1, 101):
        ____________
    print(total)
    ```

25. 在 Linux 中查看当前目录下全部文件（含隐藏文件）的详细信息，应使用的命令是 ________。

---

## 三、简答题（共 2 小题，每小题 5 分，共 10 分）

26. 简述 Django 的 MTV 架构，并说明一次 HTTP 请求从进入项目到返回响应的主要过程。

27. 简述 Vue 中父子组件通信的常用方式，并说明子组件为什么不建议直接修改父组件传入的 `props`。

---

## 四、编程题（共 1 小题，每小题 10 分，共 10 分）

28. 用 Python 编写函数 `selection_sort(nums)`，使用选择排序算法把传入的整数列表按升序排序并返回结果。
    - （1）不能使用内置的 `sorted` 函数或 `list.sort` 方法；
    - （2）在函数内对一份副本排序，不修改调用方传入的列表；

---

## 五、Python 数据分析模块（numpy + pandas + matplotlib）（共三小题，每小题 5 分，共 15 分）

### 题目一

某班级 5 名学生的 Python、数学、英语成绩如下表所示：

**表 1　学生成绩表**

| 学生 | Python | 数学 | 英语 |
| :---: | :---: | :---: | :---: |
| 张三 | 85 | 78 | 92 |
| 李四 | 90 | 88 | 76 |
| 王五 | 72 | 95 | 85 |
| 赵六 | 88 | 82 | 90 |
| 孙七 | 95 | 70 | 68 |

请使用 `numpy` 完成以下操作（要求写出完整代码）：

1. 创建上述成绩的二维数组 `scores`（行表示学生，列表示科目）。
2. 计算每位学生的总分和平均分。
3. 计算每门科目的最高分、最低分和平均分。
4. 找出总分最高的学生索引（使用 `np.argmax`），并输出该学生的各科成绩。

### 题目二

某电商销售数据文件 `sales.csv` 包含以下字段：`order_id`（订单号）、`product`（商品名称）、`category`（商品类别）、`price`（单价）、`quantity`（数量）、`order_date`（订单日期）。

请使用 `pandas` 完成以下任务（写出完整代码）：

1. 读取 `sales.csv` 文件，并查看前 5 行数据及数据基本信息。
2. 新增一列 `amount`（销售额），计算方式为 `price * quantity`。
3. 按 `category` 分组，统计各类别的总销售额和订单数量，并按总销售额降序排列。
4. 处理缺失值：若 `price` 列存在缺失值，用该列均值填充。
5. 将 `order_date` 列转换为 `datetime` 类型，并筛选出 2024 年 1 月的所有订单。

### 题目三

基于题目 2 中的电商销售数据（已计算 `amount` 列），请使用 `matplotlib` 完成以下可视化任务（写出完整代码）：

1. 绘制各商品类别总销售额的柱状图，要求：设置标题、x 轴和 y 轴标签，柱子上方显示具体数值。
2. 绘制某商品（如“手机”）每日销售额的折线图，要求：设置标题、坐标轴标签，并添加网格线。
3. 绘制各商品类别销售额占比的饼图，要求：显示百分比，并设置图例。

---

## 六、Oracle 11g 数据库（共两小题，共 15 分）

### 题目四（5 分）

某公司 Oracle 11g 数据库中有两张表：

- `employees` 表：`emp_id`（员工编号，主键）、`emp_name`（姓名）、`dept_id`（部门编号）、`salary`（工资）、`hire_date`（入职日期）
- `departments` 表：`dept_id`（部门编号，主键）、`dept_name`（部门名称）

请写出满足以下要求的 SQL 语句：

1. 查询工资高于公司平均工资的员工姓名、工资和部门名称（要求使用子查询和多表连接）。
2. 按部门统计员工人数和平均工资，要求：只显示平均工资大于 5000 的部门，并按平均工资降序排列（使用 `GROUP BY` 和 `HAVING`）。
3. 查询每个部门工资最高的员工信息（使用分析函数 `ROW_NUMBER()` 或 `RANK()` 实现）。
4. 创建一个视图 `v_emp_dept`，包含员工编号、姓名、部门名称、工资，并要求工资大于 3000。
5. 为 `employees` 表的 `salary` 列创建一个索引，并说明在什么情况下索引可能不被使用。

### 题目五（10 分）

某图书管理系统中，Oracle 11g 数据库包含以下三张表：

- `books` 表：`book_id`（图书编号，主键）、`title`（书名）、`category`（类别）、`price`（价格）、`stock`（库存数量）
- `readers` 表：`reader_id`（读者编号，主键）、`reader_name`（姓名）、`reg_date`（注册日期）
- `borrows` 表：`borrow_id`（借阅编号，主键）、`book_id`（图书编号，外键）、`reader_id`（读者编号，外键）、`borrow_date`（借阅日期）、`return_date`（归还日期，未归还为 `NULL`）

请完成以下任务：

1. 查询当前尚未归还（`return_date` 为 `NULL`）的借阅记录，显示读者姓名、书名、借阅日期，要求使用多表连接。
2. 查询从未被借阅过的图书编号和书名（要求使用子查询，可用 `NOT IN` 或 `NOT EXISTS`）。
3. 统计每位读者的借阅次数，要求：显示读者姓名和借阅次数，包括借阅次数为 0 的读者（提示：使用外连接），并按借阅次数降序排列。
4. 查询借阅次数排名前 3 的图书（使用分析函数 `RANK()` 或 `DENSE_RANK()` 实现，需考虑借阅次数相同的并列情况）。
5. 编写一个存储过程 `p_borrow_book`，实现图书借阅功能，要求：
   - a. 输入参数：图书编号 `p_book_id`、读者编号 `p_reader_id`；
   - b. 处理逻辑：
     - a. 判断该图书是否存在，若不存在则抛出异常并提示“图书不存在”；
     - b. 判断库存是否充足（`stock > 0`），若不足则抛出异常并提示“库存不足，借阅失败”；
     - c. 库存充足时，将对应图书的 `stock` 减 1，并向 `borrows` 表插入一条借阅记录（借阅日期为当前日期，`return_date` 为 `NULL`，借阅编号用序列 `seq_borrow.NEXTVAL` 生成）；
     - d. 使用 `COMMIT` 提交事务；若过程中出现异常，使用 `ROLLBACK` 回滚，并通过 `RAISE_APPLICATION_ERROR` 或异常处理块输出错误信息；

   要求使用显式游标或 `SELECT INTO` 获取图书信息，并使用 PL/SQL 异常处理块（`EXCEPTION`）处理 `NO_DATA_FOUND` 等异常。
