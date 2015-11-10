### Развертывание 

1. Установить Borland Delphi 7 + Interbase 6 на компьютер с Windows XP
2. Скопировать дистрибутив `anitiqbook13/*` с GitHub на компьютер в папку c:/BD_ANTIQ
3. Создать два alias в BDE Administrator 
 * alias к центральной БД: имя -  INTERBASE1, путь c:/BD_ANTIQ/docs/dec3.gdb (если на удаленном сервере, то прописать адрес в нужном формате)
 * alias к локальной БД: имя -  Книги, путь c:/BD_ANTIQ/client_files/client.gdb

***

![Схема развертывания](https://github.com/frolovmv/antiqbook13/blob/master/%D0%98%D0%BD%D1%84%D1%80%D0%B0%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%80%D0%BD%D0%B0%D1%8F%20%D1%81%D1%85%D0%B5%D0%BC%D0%B0.jpg)

**Все файлы установлены в c:/BD_ANTIQ, а не в c:/antiqbook13 (на картинке ошибка)** 

### Запуск
Для запуска программы выполните файл

`bd_code/START.exe`
