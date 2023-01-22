# **Документация по созданию тестирования в "OnlineTestTool" (версия 1.1)**

## **1. Текстовая часть:**
     1. Для создания тестирования необходимо загрузить к себе на устройство каталог с github ветки "main"
     2. Переход в каталог "/public" и редактирования "index.html", настройка основной статичной страницы
     3. Переход в каталог "/public/js" и редактирование "index.js". Ввод вопросов и ответов, настройка изменёний из п.2
     4. Установка NodeJS на серверный ПК
     5. Открыть консоль по пути к каталогу с программой и прописать в консоле "npm install express --save"

## **2. Практическая часть:**
     1. Копирование каталога - git clone https://github.com/SLEMSIK/Online-test.git
![image](https://user-images.githubusercontent.com/84916321/213927441-4d5e12a7-bb67-44d7-a180-4e4ef99c6180.png)
> 
     2. Переход в каталог "/public"
![image](https://user-images.githubusercontent.com/84916321/213927658-e7bd62f9-28f1-4b91-b4f2-8bf3f094c634.png)
>
     3. Открытие "index.html" и редактирование полей "title_txt_up", "settings_test_txt"
![image](https://user-images.githubusercontent.com/84916321/213927744-ffb700f2-71fd-474f-be31-2d02ba0175d0.png)
![image](https://user-images.githubusercontent.com/84916321/213927817-0bf059f8-0480-48e9-a401-e374f530a0d4.png)

>
     4. Изменение/подстройка файла под вопросы другого формата (Пример: картинки) 
        ВНИМАНИЕ: ДЛЯ ИЗМЕНЕННЫХ ВОПРОСОВ НУЖНО МЕНЯТЬ СТРУКТУРУ CSS и JS
![image](https://user-images.githubusercontent.com/84916321/213927991-b862b871-65ae-45d8-87f5-f0e8bf198edf.png)
>
     5. Переход в папку "/js"
![image](https://user-images.githubusercontent.com/84916321/213928115-354ce02c-f749-444c-80b6-e8c04613c3c7.png)
>
     6. Настройка вопросов
![image](https://user-images.githubusercontent.com/84916321/213928137-a7fd9163-6940-42e4-9fd2-4233988d00b5.png)
>
     7. Настройка изменённых вопросов на примере картинок (Если вопросы текстовые, то п7 пропускается)
**Отключить отображение картинок**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213928197-d9dbc16a-c072-4bc1-985b-861bb4fd76bb.png)
<br><br>**В нужном вопросе включить отображение картинки**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213928254-449f2607-abac-40d0-b8ce-e5c1e8524a47.png)
<br><br>**Переход в папку "/css"**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213928347-0815640d-3faa-40c7-b6e1-0ca23dba7e17.png)
<br><br>**Изменение файла "question.css" как указанно ниже**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213928646-92e2425c-9439-401a-9b34-58cb01cc21a5.png)
>
     8. Установка NodeJS
**Переходим на сайт "nodejs.org" и скачиваем LTS версию**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213929058-244447f0-33b8-4be2-adbc-928190e96323.png)
>
     9. Установка express
**Переходим в корневую папку проекта и открываем через терминал. **

**Прописываем команду "npm install express --save"**<br><br>
![image](https://user-images.githubusercontent.com/84916321/213929308-40536f9d-35ea-4d8d-8cab-149265ec480f.png)
