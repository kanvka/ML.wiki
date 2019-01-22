Plan


Global:


1.	Introduce yourself
2.	Everything about CV
3.	Data science and Machine learning talking stuff ( definition, main rules, concepts, your thoughts)
4.	Basic math and statistics principles
5.	Machine learning models
6.	Deep learning models
7.	Library’s
8.	SQL
9.	Everything about Spark
10.	 Three projects


Courses:


1.	Complete Python Bootcamp – 24h
2.	Machine Learning A-Z – 41h
3.	Deep Learning A-Z – 22,5h
4.	Complete SQL –  8,5h
5.	Complete TensorFlow – 10h
6.	Ultimate Hadoop – 14,5
7.	Spark Python – 5h
8.	Spark Scala – 7,5 h
9.	Linux in 5 days – 5,5 h

What can I do at work:


1.	Planning
2.	Learn projects 1) Churn, 2) Web, 3) Taxi in R
3.	Conspectus: write theory (math and ML) and translate it to English
4.	Finding materials
5.	Work at your CV and “explain yourself” in English

What can I do at home:


1.	All from «What can I do at work»
2.	Watch courses
3.	Conspectus: write  example code (python, R, Scala(possible))
4.	Conspectus: write theory (Deep Learning, SQL, python (include library’s), Hadoop( spark, hive, etc.)) and translate it to English
5. Make cheat-sheets



Models ML:
1) Regression:
1.1	Simple Linear Regression 
1.2	Multiple Linear Regression 
1.3	1.3 Polynomial Regression 
1.4	SVR 
1.5	Decision Tree Regression
1.6	Random Forest Regression 
1.7 Evaluating Regression Models Performance 
2) Classification:
2.1	Logistic Regression 
2.2	K-Nearest Neighbors (K-NN)
2.3	Support Vector Machine (SVM) 
2.4	Kernel SVM 
2.5	Naive Bayes
2.6	Decision Tree Classification
2.7	Random Forest Classification
2.8	Evaluating Classification Models Performance
3) Clustering:
3.1	K-Means Clustering
3.2	Hierarchical Clustering

1.	Общие слова
2.	Обучение на размеченных данных или обучение с учителем:
2.1	Постановка задачи
2.2	Задача бинарной классификации
2.3	Задача многоклассовой классификации
2.4	Задача регрессии
2.5	Задача ранжирования
3.	Обучение без учителя
3.1	Постановка задачи
3.2	Задача кластеризации
3.3	Задача визуализации
3.4	Поиск аномалий
4.	Задача линейной регрессии:
4.1	Постановка задачи
4.2	Функционал ошибки
4.3	Аналитическое решение
4.4	Численное решение ( Градиентный спуск)

So, for today we will talk about methods of machine learning. In the first part there are will be a quick review of basic concepts and methods of machine learning. In the second part will be the explanation of simple linear regression one of the basic methods of machine learning.
So… the amount of information growing up every year and we need and want to use this information and make some conclusions. Globally there are two types of tasks. The first one is supervise learning. For example we want to predict a price of dollar depends on the oil and gold.  And we have historical dataset of USD, price of oil and gold. We want to find the law of dependence of these objects in the form of an equation USD=a*oil+b*gold+c.  So in this case we have information about price of oil and gold in past and this is our features. Let’s define matrix X consists of time series of price of oil and gold and name it matrix of features. Is it clear? And also we have information about USD and this is the answers. Let’s define vector y consists of time series of USD and name it vector of answers. Let define vector consists of a,b,c as w and name it vector of weights. In this case if we add one more column consists of ones in matrix X we can rewrite our equation as y=X*w. Do you remember how to multiply matrix on matrix or on vector. These kinds of machine learning where we have both features and answers are called supervise learning.  
 For now a quick review of examples of supervise learning:
1.	The first one is Binary classification problem. For example churn problem. We want to predict the churn of customers. There are just two situations: customer will leave or stay. In case of binary classification problem vector of answers consists of two values. Usually it’s one and minus one or one and zero.
2.	The second one is multiclass classification problem.  In this case we have more than two classes. For example we want to predict a type of a car and there are fore types of cars. Vector of answer will consists of zero, one, two, and three. Is it clear?
3.	The third one is regression. In this case vector of answers will consists of real numbers. This situation was considered when we solved problem of prediction of dollar.



Then, for now a unsupervised learning:

В задаче кластеризации обучающая выборка x1; :::; xl состоит только из объектов, но не содержит ответы на них, а также одновременно является и тестовой выборкой. Требуется расставить метки y1; :::; yl таким образом, чтобы похожие друг на друга объекты имели одинаковую метку, то есть разбить все объекты на некоторое количество групп. Бывает основная кластеризация, когда она не используется для решения другой задачи. А бывает вспомогательная кластеризация, когда разбиение на клстеры явлется промежуточным этапом в решении задачи. Например, в задаче, которую я сейчас решаю нужно спрогнозировать загруженность в разных районах нью-йорка в ближайшие часы. Есть 2500 района Нью йорка, можно сначала объединить соответствующие районы в кластеры и для разных кластеров по отдельности решать задачу. У меня получилось три кластера и я фактически решаю три задачи.

So, for now linear regression model. As we discussed we have matrix of features X, vector of answers y, vector of weights w and equation y=X*w. This equation is ideal situation and in fact we have an error and real equation is y=X*w+eps. Lets define y_hat=X*w without eps and let’s define function of error Q(x)=(y-y_hat)^2.
We want to minimize this function case if we have parameters of weight with witch our function in minimum so we have the best model. So we want to find minimum and there are two ways to solve this problem – analytic and numerical decisions. 

The first one is analytic decision: As you remember from the last lesson if we want to fine a minimum of the function we should calculate derivative of this function and solve the equation derivative of function equal zero. So after several mathematics operations we can find  (w=) as decision of this equation. But, as you can see in this case we have matrix in power of minus one. To perform this operation we should use a large computing power of processor and wait a long time while all  calculations will be complete. Because of this there are another way to solve our problem.





Здравствуйте, меня зовут Замковой Владислав. Я заинтересован в вакансии на позицию джуниор дата саентиста. В 2015 года закончил механико-математический факультет, после чего устроился работать в Россельхозбанк. Первый полтора года в Россельхозбанке я работал в качестве дата-саентиста в департаменте рисков. Моей основной задачей было построение предсказательных моделей активов и пассивов банка. Идея была в том, что объёмы активов и пассивов банка зависят от макропараметров, таких как ВВП и показатель инфляции и своих собственных значений в прошлом. Исходя из этого предположения происходило построение авторегрессионных моделей. Соответственно при работе с каждым активом и пассивом Банка я проходил весь цикл построения модели, начиная со сбора и очистки данных, заканчивая проверкой статистических гипотез и бэк тестингом. В результате на основе построенных моделей мною были написаны свыше десяти методологий, которые были успешно приняты Банком.

Так же хотелось бы отметить, что последние пол года я активно изучаю машинное обучение и глубокое обучение. Делаю я посредством прохождения специализации от МФТИ и Яндекса на coursera.org. В рамках этой специализации я успешно прошёл курсы по базовым техникам машинного обучения на размеченных данных, поиску структуры в данных, построению выводов, так же освоил решения типичных задач,с помощью методов машинного обучения, возникающих в индустриях ( таких как задача оттока пользователей,  идентификация интернет пользователей и предсказание временных рядов) с



