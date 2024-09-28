# **Процесс разработки проекта Filmorate**
## 1. Выбираем задачу из списка TODO https://github.com/users/Abnormalized/projects/3
    1.1 Выбираем себя из списка Assignees (обычно это делает тимлид)
    1.2 Нажимаем Convert to issue
![1](https://github.com/user-attachments/assets/82e88d51-1119-4b2c-af98-d9411d117597)
## 2. Создаем  от ветки dvelop свою ветку ветку для реализации задачи
![2](https://github.com/user-attachments/assets/a8be9c32-3cd6-4051-8e83-36a7ebe22dcf)
## 3. Реализуем задачу
    3.1 Коммиты должны начинаться с заголовка Filmorate #<N>, где N - номер issue https://github.com/Abnormalized/Filmorate/issues
    3.2 Реализация задачи заканчивается успешным прохождением соответствующего теста из директории postman-tests
![postma-tests](https://github.com/user-attachments/assets/9074fbca-804d-4c39-b64f-2831f6088cc1)
## 4. Создаем Pull Request (PR) из своей ветки в ветку develop
    4.1 Добавляем ревьюеров (предлагаю добавлять сразу всех, чтобы каждый был в курсе статуса PR)
    4.1 В случае возникновения конфликта с develop следуем rebase-стратегии
      - В своей ветке выполняем команду git pull --rebase origin develop (команда накладывает ваши коммиты после последнего в develop)
      - Разрешаем конфликты локльно, если они есть
      - Пушим изменения в удаленную ветку git push -f (-f force push нужен потому, что git pull --rebase меняет хеши коммитов)
      - Запускаем postman-тест
    4.2 Дожидаемся аппрува от двух ревьюеров
    4.3 Мержим PR как показано на картинке
![mrege+rebase](https://github.com/user-attachments/assets/b2510a96-a0af-4131-93da-48f6c1f90b7b)
