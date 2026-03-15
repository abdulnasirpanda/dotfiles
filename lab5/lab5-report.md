# Лабораторная работа №5
## Настройка рабочей среды

**Студент:** Юсуф Абдулнасир Абубакар  
**Группа:** НКАБд-06-25  
**Дата:** 14 марта 2026 г.

---

## 1. Цель работы
- Установка и настройка менеджера паролей `pass`
- Создание GPG-ключа для шифрования паролей
- Инициализация хранилища паролей с поддержкой git
- Установка `chezmoi` для управления конфигурационными файлами
- Добавление файла `.bashrc` под управление chezmoi
- Отправка dotfiles на GitHub

---

## 2. Выполнение работы

### 2.1 Установка pass и pass-otp
```bash
$ sudo dnf install pass pass-otp -y
2.2 Создание GPG-ключа
$ gpg --full-generate-key
2.3 Инициализация хранилища паролей
$ pass init yusufabdulnasir8@gmail.com
$ pass git init
2.4 Добавление тестового пароля
$ pass insert test/hello
$ pass test/hello
2.5 Установка chezmoi
$ sudo dnf install chezmoi -y
$ chezmoi --version
$ chezmoi doctor
2.6 Добавление .bashrc под управление chezmoi

$ chezmoi add ~/.bashrc
$ chezmoi edit ~/.bashrc
$ chezmoi diff
$ chezmoi apply -v
2.7 Отправка на GitHub


$ cd ~/.local/share/chezmoi
$ git remote add origin https://github.com/abdulnasirpanda/dotfiles.git
$ git push -u origin master
3. Ссылка на GitHub репозиторий
https://github.com/abdulnasirpanda/dotfiles
4. Выводы

В ходе лабораторной работы был установлен и настроен менеджер паролей pass, создан GPG-ключ, инициализировано хранилище паролей с поддержкой git. Также был установлен chezmoi для управления конфигурационными файлами, файл .bashrc добавлен под его управление и отправлен на GitHub в репозиторий dotfiles. Все задачи выполнены успешно.
