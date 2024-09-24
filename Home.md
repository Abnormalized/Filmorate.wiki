# **Процесс разработки проекта Filmorate**

## 1. Выбираем задачу из списка TODO https://github.com/users/Abnormalized/projects/3

    1.1 Выбираем себя из списка Assignees (вообзе это делает тимлид)
    1.2 Нажимаем Convert to issue

![1](https://github.com/user-attachments/assets/82e88d51-1119-4b2c-af98-d9411d117597)

## 2. Создаем ветку для реализации задачи

![2](https://github.com/user-attachments/assets/a8be9c32-3cd6-4051-8e83-36a7ebe22dcf)

## 3. Реализуем задачу

   3.1 Коммиты должны начинаться с заголовка Filmorate #<N>, где N - номер issue https://github.com/Abnormalized/Filmorate/issues
   3.2 Реализация задачи заканчивается успешным прохождением

 соответствующего теста из директории postman-tests

## 4. Выкладываем Pull Request (PR) и добавляем ревьюеров

    4.1 В случае возниконовения конфликта с develop следуем rebase-стратегии
      - В своей ветке выполняем команду git pull --rebase origin develop
      - Разрешаем конфликты локльно, если они есть
      - Запускаем postman-тест
    4.2 Дожидаемся аппрува от ревьюеров
    4.3 Мержим PR    
